## `sources/llvm-project/llvm/include/llvm/Demangle/ItaniumDemangle.h`
- Purpose: header-only core of LLVM’s Itanium ABI demangler. It defines the demangler AST, printing rules, parser state machine, and most recursive-descent parsing logic for names, types, expressions, template arguments, special names, and full encodings.
- Important symbols/configuration: `PODSmallVector` is the internal trivially-copyable scratch container; `Node` is the AST base with `Kind`, precedence, and cached `RHS/Array/Function` traits; `NodeArray` is the common slice type for variadic children; `AbstractManglingParser<Derived, Alloc>` is the CRTP parser with substitution tables, template-parameter tracking, forward-template-reference resolution, and allocator-backed node construction; `Ops[]` is the encoded operator lookup table; `FloatData` plus `FloatLiteralImpl` handle literal decoding.
- Dependencies: relies directly on `DemangleConfig.h` macros, `StringViewExtras.h` for `starts_with`, `Utility.h` for `OutputBuffer` and `ScopedOverride`, and `ItaniumNodes.def` for the X-macro node registry. Parser allocation is abstracted through the `Alloc` template, so the header expects an allocator with `makeNode`, `allocateNodeArray`, and `reset`.
- Integration role: this is the main implementation substrate behind LLVM’s Itanium demangling entry points. AST nodes are printed through `OutputBuffer::printLeft/printRight`, and the parser builds nodes in mangling order while maintaining ABI substitution and template-argument state.
- Risks: malformed manglings can create cycles, so several nodes (`ReferenceType`, `ForwardTemplateReference`) contain explicit reentrancy/cycle guards; template-parameter tracking is intentionally incomplete in some constrained/generic-lambda cases and falls back to raw numbering text; the file uses manual memory management and `std::abort()` on allocation failure; the LLVM copy is explicitly duplicated from `libcxxabi`, so divergence is a maintenance hazard.
- Study notes: start from `parse()`, then trace `parseEncoding()`, `parseName()`, `parseType()`, and `parseExpr()`. The left/right printing split is the key to understanding function, pointer, reference, and array formatting. Parameter-pack expansion behavior is encoded in `OutputBuffer` state, not just in node shape.

## `sources/llvm-project/llvm/include/llvm/Demangle/ItaniumNodes.def`
- Purpose: single X-macro list of every Itanium demangler AST node kind.
- Important symbols/configuration: each `NODE(...)` entry feeds multiple generated constructs in `ItaniumDemangle.h`, including `Node::Kind`, `Node::visit`, and `NodeKind<T>` specializations.
- Dependencies: requires the includer to define `NODE` first; otherwise it errors out. It has no standalone logic.
- Integration role: this file is the canonical registry that keeps enum values, visitor dispatch, and type-to-kind mapping synchronized across the Itanium demangler.
- Risks: adding/removing/renaming a node without updating this list breaks compile-time generation or runtime dispatch; ordering changes can matter anywhere code assumes enum stability within the generated switch tables.
- Study notes: when reviewing or extending the node hierarchy, diff this file against the concrete class declarations in `ItaniumDemangle.h` first.

## `sources/llvm-project/llvm/include/llvm/Demangle/MicrosoftDemangle.h`
- Purpose: public/parser-facing header for LLVM’s MSVC demangler. It declares the arena allocator, back-reference state, parse modes, and the `Demangler` class with its recursive-descent entry points.
- Important symbols/configuration: `ArenaAllocator` is the bump-style storage with no destructor calls for contained objects; `BackrefContext` stores the ABI-limited back-reference tables for names and function parameters; `QualifierMangleMode`, `NameBackrefBehavior`, and `FunctionIdentifierCodeGroup` guide parsing decisions; `Demangler::parse` and `parseTagUniqueName` are the public entry points; `Error`, `Arena`, and `Backrefs` hold parser state.
- Dependencies: includes `Demangle.h`, `DemangleConfig.h`, and `MicrosoftDemangleNodes.h`. It also depends on `std::string_view` and `std::optional`-style APIs in signatures, so it is tightly coupled to the node definitions and external demangle entry points.
- Integration role: this is the MSVC-side counterpart to the Itanium parser, building a `SymbolNode` tree that is later rendered through node `output()` methods using the shared `OutputBuffer` abstraction.
- Risks: the allocator’s “no dtors” rule means node types must stay simple and allocator-compatible; parsing consumes the input `std::string_view` in place, so callers must treat it as mutable state; back-reference storage is small and ABI-shaped, so logic around `NamesCount` and `FunctionParamCount` is sensitive.
- Study notes: the most important control points are `demangleEncodedSymbol`, `demangleType`, `demangleFunctionEncoding`, and the backref helpers. Compare this header with `MicrosoftDemangleNodes.h` to map parser routines to produced node shapes.

## `sources/llvm-project/llvm/include/llvm/Demangle/MicrosoftDemangleNodes.h`
- Purpose: AST model for the MSVC demangler, plus the enums that define qualifiers, calling conventions, intrinsic operators, symbol kinds, and output flags.
- Important symbols/configuration: `Node` and `TypeNode` are the core output interfaces; `NodeKind` is range-partitioned so many `classof` helpers depend on enum interval layout; `FunctionSignatureNode`, `PointerTypeNode`, `TagTypeNode`, `ArrayTypeNode`, `QualifiedNameNode`, and `SymbolNode` subclasses represent most demangled structure; `PointerAuthQualifierNode` covers `__ptrauth` arguments.
- Dependencies: uses `DemangleConfig.h`, standard containers/views, and aliases `itanium_demangle::OutputBuffer` rather than defining a separate printer. Most `output` methods are only declared here and implemented elsewhere.
- Integration role: this is the structural contract between the Microsoft parser and stringification code. The parser in `MicrosoftDemangle.h` allocates and wires these nodes; renderers consume them through `outputPre/outputPost/output`.
- Risks: raw pointers and arena ownership mean lifetime is external and non-obvious; incorrect `NodeKind` range edits can silently break LLVM-style RTTI via `classof`; formatting behavior depends on `OutputFlags`, so callers can get materially different output from the same tree.
- Study notes: separate the model into three layers while reading: identifiers, types, and symbols. `FunctionSignatureNode` and `QualifiedNameNode` are the main hubs that connect those layers.

## `sources/llvm-project/llvm/include/llvm/Demangle/StringViewExtras.h`
- Purpose: tiny helper header adding `starts_with` overloads for `std::string_view` and `char`.
- Important symbols/configuration: `starts_with(std::string_view, char)` checks first-character match; `starts_with(std::string_view, std::string_view)` does prefix comparison by truncating a copy of the haystack view.
- Dependencies: only `DemangleConfig.h` and `<string_view>`.
- Integration role: used throughout the demanglers, especially the Itanium parser, to avoid heavier library dependencies for very common prefix checks.
- Risks: functionality is intentionally minimal; callers needing richer string-view utilities must supply them elsewhere. The string-view overload works on a by-value copy, so its `remove_suffix` mutation is safe but easy to misread.
- Study notes: this file is simple, but it is on hot parsing paths, so its minimalism is deliberate.

## `sources/llvm-project/llvm/include/llvm/Demangle/Utility.h`
- Purpose: shared low-level support for demangler output and temporary state overrides.
- Important symbols/configuration: `OutputBuffer` manages a growable raw buffer, append/prepend/insert operations, numeric formatting, and printing hooks; `CurrentPackIndex`/`CurrentPackMax` carry parameter-pack expansion state; `TemplateTracker` tracks parentheses while printing template arguments; `ScopedOverride<T>` is the generic RAII state-swap helper used heavily in parsing and printing.
- Dependencies: `DemangleConfig.h`, standard headers for arrays, memory ops, limits, and views; it forward-declares `Node` and expects node-specific `printLeft/printRight` behavior elsewhere.
- Integration role: both demanglers share this printer infrastructure. Itanium nodes call `printLeft/printRight` directly through it, and Microsoft nodes reuse the same `OutputBuffer` for final formatting.
- Risks: manual `realloc`-based storage means no automatic null termination or ownership safety; insertion/deletion notifications matter for subclasses overriding buffer bookkeeping; signed integer output goes through `std::abs`, which deserves scrutiny around extreme negative values.
- Study notes: understand `printOpen/printClose` and the template-paren tracker before reading expression printers in `ItaniumDemangle.h`; many formatting corner cases depend on that state, not only on AST structure.
