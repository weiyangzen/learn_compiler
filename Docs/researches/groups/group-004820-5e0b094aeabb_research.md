## `sources/llvm-project/clang/lib/AST/ASTDiagnostic.cpp`
Purpose: diagnostic-side formatting for AST-backed arguments, especially `QualType` pretty-printing, selective desugaring, template-diff rendering, and UTF code-unit display. This is the bridge between internal AST/type structures and user-facing diagnostic text.

Important symbols/configuration:
- `desugarForDiagnostic(ASTContext &, QualType, bool &)`: central selective desugaring routine. It strips “unhelpful” sugar (`UsingType`, `ParenType`, `MacroQualifiedType`, `AttributedType`, `AdjustedType`, sugared `AutoType`, some template/array/function forms) while preserving special cases that should stay sugared (`va_list`, Objective-C magic types, vector types, anon-type primary typedefs).
- `ConvertTypeToDiagnosticString(...)`: decides whether to print plain `'T'`, `'T' (aka 'U')`, or vector decorations. It also suppresses repeated `aka` output and can force `aka` when multiple distinct types stringify identically in the same diagnostic.
- `FormatASTNodeDiagnosticArgument(...)`: main dispatcher for `DiagnosticsEngine::ArgumentKind`; formats address spaces, qualifiers, qualtypes, decl names, decl contexts, attributes, expressions, and template diff pairs.
- `TemplateDiff`: large internal formatter for template-specialization differences. It builds a `DiffTree`, compares template/type/non-type/template-template arguments, and emits either inline or tree-formatted diff output with optional color highlighting.
- `FormatUTFCodeUnitAsCodepoint(unsigned, QualType)`: prints a single UTF code unit either as escaped UTF-8 text or `<HEX>` when the code unit is not a standalone code point.

Dependencies:
- Heavy dependence on Clang AST internals: `ASTContext`, `QualType`, `Type` hierarchy, `TemplateArgument`, `Decl`/`Expr` classes, Objective-C type nodes, lambda detection, attributes.
- Uses LLVM support utilities for strings, UTF conversion, formatting, `APSInt`, `raw_ostream`, and `SmallVector`.

Integration role:
- This file is on the critical path for human-readable diagnostics emitted by semantic analysis and template/type checking.
- `FormatASTNodeDiagnosticArgument` is the public hook consumed by the diagnostics engine when AST payloads are interpolated into messages.
- Template diff support is especially important for explaining mismatched template arguments in a compact but structured way.

Risks:
- Very branch-heavy desugaring logic; new `Type` subclasses or template argument forms can silently degrade diagnostic quality if not added here.
- `TemplateDiff` has many special cases and asserts; unsupported argument kinds such as `StructuralValue` explicitly fall back poorly.
- String-based ambiguity handling (`ForceAKA`) depends on printed forms, so printing-policy changes can affect diagnostic behavior.
- Comments note known gaps: repeated `std::string` cost, incomplete `ak_declcontext` repeated-desugar handling, and missing APValue/structural NTTP diffing.

Study notes:
- Read `desugarForDiagnostic` first; it defines the file’s “user-friendly type text” policy.
- Then trace `ConvertTypeToDiagnosticString` to see when desugared output is actually surfaced.
- `TemplateDiff::DiffTemplate` plus `TreeToString` are the core compare/emit phases; the rest of `TemplateDiff` mostly normalizes specific argument categories for those phases.
- The file prefers preserving familiar spelling over canonical truth when canonicalization would harm readability.

## `sources/llvm-project/clang/lib/AST/ASTDumper.cpp`
Purpose: implementation of AST dump entry points for many AST node categories, plus helper logic for template declarations, invalid `DeclContext`s, and lookup-table dumping. This is debugging/introspection infrastructure rather than end-user diagnostic formatting.

Important symbols/configuration:
- `ASTDumper::dumpInvalidDeclContext(const DeclContext *)`: prints a guarded representation for corrupt/invalid `DeclContext`s instead of asserting on a bad cast.
- `ASTDumper::dumpLookups(const DeclContext *, bool DumpDecls)`: dumps `StoredDeclsMap` contents, primary-context relationships, hidden declarations, and optionally walks redeclaration chains earliest-first.
- `dumpTemplateDeclSpecialization(...)` and `dumpTemplateDecl(...)`: shared helpers for `FunctionTemplateDecl`, `ClassTemplateDecl`, and `VarTemplateDecl`; they decide when to visit full specializations vs only dumping references and whether explicit instantiations are included.
- Public dump entry points are added for many AST-facing types: `QualType`, `Type`, `TypeLoc`, `Decl`, `DeclContext`, `Stmt`, `Comment`, `APValue`, `ConceptReference`, `TemplateName`, `TemplateArgument`.
- `Decl::dump(raw_ostream &, bool Deserialize, ASTDumpOutputFormat Format)`: key dispatcher choosing text dump via `ASTDumper` or JSON dump via `JSONDumper`.

Dependencies:
- `ASTDumper` interface plus AST subsystems such as concepts, lookup tables, source management, comments, and JSON dumping.
- `SourceManager`, printing policy, diagnostics color settings, and comment command traits are pulled from `ASTContext`.
- Uses LLVM `raw_ostream` and `LLVM_DUMP_METHOD` hooks for debugger-friendly APIs.

Integration role:
- Provides the concrete implementation behind ubiquitous `.dump()` debugging methods on AST entities.
- Serves both textual and JSON AST dump consumers.
- Supports debugging serialized/external lookup state through `Deserialize` and `hasExternalVisibleStorage()` paths.

Risks:
- Dump behavior is traversal-mode-sensitive: `dumpTemplateDecl` only visits specializations when `GetTraversalKind() == TK_AsIs`.
- Template specialization dumping includes a FIXME about `redecls()` sometimes yielding less-specific types; this implies brittle type assumptions around redeclaration chains.
- `DeclContext::dumpAsDecl` and `dumpInvalidDeclContext` are defensive against invalid AST state, so callers may encounter partial output instead of strong guarantees.
- `Decl::dump(..., ADOF_JSON)` ignores `Deserialize` with a FIXME, so JSON and text dump modes are not behaviorally identical.

Study notes:
- This file is mostly plumbing and entry points; the actual node-by-node formatting lives in `ASTDumper`/`JSONDumper` implementations elsewhere.
- The most substantive local logic is in lookup dumping and template specialization traversal rules.
- For debugger usage, note the consistent pattern: construct dumper with `Context.getDiagnostics().getShowColors()` when context exists, otherwise disable colors.
