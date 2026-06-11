## `sources/llvm-project/clang/include/clang/APINotes/Types.h`
- Purpose: defines the in-memory schema for Clang API notes metadata, especially Swift/ObjC/C++ interop annotations, nullability, ownership, and enum/tag/typedef decoration.
- Important symbols: `CommonEntityInfo`, `CommonTypeInfo`, `ContextInfo`, `VariableInfo`, `ParamInfo`, `FunctionInfo`, `TagInfo`, `TypedefInfo`, plus enums like `RetainCountConventionKind`, `EnumExtensibilityKind`, `SwiftNewTypeKind`, `SwiftSafetyKind`.
- Data model style: heavily uses bitfields plus `std::optional` and strings; merge behavior is centralized in `operator|=` overloads so overlay/default application order matters.
- Dependencies: `clang/Basic/Specifiers.h` for `NullabilityKind` / `NullabilityKindOrNone`; LLVM `ArrayRef`, `StringRef`, `raw_ostream`.
- Integration role: this is the core header other API-notes readers/writers/mergers must match; `ContextID`, `ContextKind`, `Context`, and `ObjCSelectorRef` are lightweight IDs/references used by higher-level storage/lookup code.
- Visible risks:
  - `CommonTypeInfo::operator|=` uses `if (SwiftConformance) setSwiftConformance(...)`; this looks asymmetric with the other merge rules and may overwrite existing conformance only when already set, rather than when absent.
  - `FunctionInfo::addTypeInfo` asserts `index <= getMaxNullabilityIndex()`, but the payload is a 64-bit bitfield packed in 2-bit slots; allowing the max index may permit a shift at the bit-width boundary.
  - Many getters return `std::optional`; callers must distinguish “unset” from explicit false/none.
- Study notes: pay attention to “audited” flags versus actual values. Several tri-state or optional APIs encode “annotation absent” separately from “annotation explicitly false”.

## `sources/llvm-project/clang/include/clang/AST/APNumericStorage.h`
- Purpose: compact storage helper for `APInt` / `APFloat` payloads inside AST nodes without leaking heap allocations that normal APInt/APFloat internals might perform.
- Important symbols: `APNumericStorage`, `APIntStorage`, `APFloatStorage`.
- Design: stores small values inline in `uint64_t VAL`; larger values use `uint64_t *pVal`. `BitWidth` decides which representation is active via `hasAllocation()`.
- Dependencies: LLVM `APInt`, `APFloat`; Clang `ASTContext` allocator via `setIntValue`.
- Integration role: intended for literal-like AST nodes (`IntegerLiteral`, `FloatingLiteral`, `EnumConstantDecl`) that live in `ASTContext` bump allocation and therefore need allocator-aware numeric backing storage.
- Visible risks: copy/assignment are deleted, so these storage wrappers are non-copyable and must be embedded/managed carefully; `setIntValue` is only declared here, so allocator and ownership correctness lives elsewhere.
- Study notes: `APFloatStorage` serializes floats through `bitcastToAPInt()`, so semantics must always be supplied on read via `getValue(const llvm::fltSemantics&)`.

## `sources/llvm-project/clang/include/clang/AST/APValue.h`
- Purpose: defines `APValue`, Clang’s discriminated union for constant-evaluation results: integers, floats, fixed-point, complex values, lvalues, vectors, matrices, arrays, structs, unions, member pointers, and address-label diffs.
- Important symbols: `APValue::ValueKind`, `APValue::LValueBase`, `LValuePathEntry`, `TypeInfoLValue`, `DynamicAllocLValue`, `ASTConstraintSatisfaction`-style trailing storage is not here; this file instead uses manual placement-new over `AlignedCharArrayUnion`.
- Dependencies: LLVM `APFloat`, `APSInt`, `APFixedPoint`, `FoldingSet`, `PointerUnion`, `PointerIntPair`; many AST forward decls (`Expr`, `FieldDecl`, `ValueDecl`, `Type`, `QualType`, `CharUnits`).
- Integration role: central value container for constexpr evaluation, template argument objects, serialization/import, diagnostics/dumping, and folding-set profiling.
- Memory/lifetime model: non-trivial manual union management. `Kind` drives accessors, `DestroyDataAndMakeUninit()` tears down active members, and vector/matrix/array/struct payloads own `new[]`-allocated `APValue` arrays.
- Visible risks:
  - correctness depends on strict `Kind` discipline; most accessors are `assert`-guarded only.
  - copy/move/destructor paths are complex because payload members range from trivial scalars to heap-owned arrays and opaque lvalue path state.
  - `LValueBase`/`DynamicAllocLValue` depend on low-bit pointer packing assumptions (`NumLowBitsAvailable = 3`).
- Study notes: this header is best read in layers: scalar kinds first, then lvalue representation (`Base + Offset + Path`), then aggregate storage structs (`Vec`, `Mat`, `Arr`, `StructData`, `UnionData`), then builder/accessor APIs.

## `sources/llvm-project/clang/include/clang/AST/AST.h`
- Purpose: umbrella include that re-exports the main Clang AST surface.
- Important symbols: none of its own; it includes `ASTContext`, `Decl*`, `Expr*`, `StmtVisitor`, and `Type`.
- Dependencies: direct header aggregation only.
- Integration role: convenience include for users that want most AST interfaces without selecting individual headers.
- Risks: broad include footprint can increase compile time and transitive dependency exposure.
- Study notes: not a logic file; use it to understand top-level AST module boundaries.

## `sources/llvm-project/clang/include/clang/AST/ASTConcept.h`
- Purpose: AST-side data structures for C++ concepts, concept references, type constraints, and stored constraint satisfaction results.
- Important symbols: `ConstraintSubstitutionDiagnostic`, `UnsatisfiedConstraintRecord`, `ConstraintSatisfaction`, `ASTConstraintSatisfaction`, `ConceptReference`, `TypeConstraint`.
- Dependencies: declaration names, nested name specifiers, template arguments, source locations, LLVM `FoldingSet`, `PointerUnion`, `SmallVector`, and `TrailingObjects`.
- Integration role: represents concept syntax as written (`ConceptReference`), semantic satisfaction/diagnostic details (`ConstraintSatisfaction`), and AST-storable compact copies (`ASTConstraintSatisfaction`).
- Visible risks:
  - `UnsatisfiedConstraintRecord` is a tagged union over pointers to disparate node/diagnostic types, so consumers must branch carefully.
  - `ConstraintSatisfaction` is not AST-stable by comment; only `ASTConstraintSatisfaction` is safe to persist in AST nodes.
- Study notes: `TypeConstraint` is mostly a thin wrapper around `ConceptReference` plus the synthesized “immediately-declared constraint”; many callers should prefer operating on `ConceptReference` directly.

## `sources/llvm-project/clang/include/clang/AST/ASTConsumer.h`
- Purpose: defines the callback interface between AST production and AST consumers.
- Important symbols: `ASTConsumer` virtual hooks such as `Initialize`, `HandleTopLevelDecl`, `HandleTranslationUnit`, `HandleTagDeclDefinition`, `HandleImplicitImportDecl`, `HandleVTable`, `GetASTMutationListener`, `shouldSkipFunctionBody`.
- Dependencies: only forward declarations; intentionally lightweight.
- Integration role: parser, deserializer, and semantic analysis drive these callbacks so tooling/plugins/codegen-like clients can observe or act on AST events without owning AST construction.
- Visible risks: many hooks have permissive defaults; forgetting to override the right callback can silently miss data. `HandleTopLevelDecl`’s return value can abort parsing.
- Study notes: the `SemaConsumer` friendship and `SemaConsumer` flag show this interface is also used by semantic-analysis-aware consumers, not just read-only AST walkers.

## `sources/llvm-project/clang/include/clang/AST/ASTContext.h`
- Purpose: the central long-lived allocator, uniquing table, side-table manager, type factory, layout cache, declaration metadata store, and semantic utility hub for Clang ASTs.
- Important subsystems:
  - Type uniquing/folding sets for almost every `Type` subclass.
  - AST/node allocation via `llvm::BumpPtrAllocator`.
  - Caches for record layouts, type info, comments, template instantiation metadata, overridden methods, merged module definitions, SYCL kernels, ObjC implementation mappings, mangling numbers, and more.
  - Builtin/canonical type singletons (`IntTy`, `FloatTy`, `ObjCBuiltinIdTy`, etc.).
- Dependencies: nearly every major AST and basic subsystem plus many LLVM containers and support types.
- Integration role: this is the ownership and lookup backbone for the entire AST layer. Most AST nodes are allocated from it; most type construction, canonicalization, layout, compatibility, and language-specific helper queries route through it.
- Allocation contract: AST objects are bump-allocated and normally never individually freed; explicit deallocation hooks exist for non-trivial side allocations via `AddDeallocation` / `addDestruction`.
- Visible risks:
  - the header exposes a very large mutable surface with many side tables; cache invalidation and lifecycle sequencing are critical.
  - `cleanup()` intentionally renders much of the context unusable afterward.
  - many APIs assume complete/non-dependent types or specific language modes; misuse often yields asserts or null/empty `QualType`.
- Study notes:
  - Read this as a set of domains: allocation, type construction, type queries/layout, comments/docs, template instantiation metadata, ObjC support, module/import tracking, codegen-facing helpers.
  - The placement `operator new` / `new[]` definitions at the bottom are ABI-relevant for all AST node allocation patterns.
  - `DenseMapInfo<FoldingSetNodeID>` specialization is defined here to enable `FoldingSetNodeID` as a dense key.

## `sources/llvm-project/clang/include/clang/AST/ASTContextAllocate.h`
- Purpose: declares the ASTContext placement `new` / `new[]` and matching `delete` overloads separately from the heavy `ASTContext.h`.
- Important symbols: `operator new(size_t, const clang::ASTContext&, size_t)`, array form, and the matching placement deletes.
- Dependencies: only forward declaration of `ASTContext` and `<cstddef>`.
- Integration role: lightweight include for files that need ASTContext-backed allocation syntax without including the full ASTContext definition.
- Risks: comments explicitly require these declarations to stay synchronized with definitions in `ASTContext.h`.
- Study notes: this is purely an allocation API shim; memory still belongs to `ASTContext` and must not be freed with normal `delete`.

## `sources/llvm-project/clang/include/clang/AST/ASTDiagnostic.h`
- Purpose: declares AST-specific diagnostic formatting helpers.
- Important symbols: `FormatASTNodeDiagnosticArgument`, `desugarForDiagnostic`, `FormatUTFCodeUnitAsCodepoint`.
- Dependencies: `clang/AST/Type.h`, `clang/Basic/Diagnostic.h`, `clang/Basic/DiagnosticAST.h`.
- Integration role: lets the diagnostics engine print AST entities meaningfully, especially `QualType` and other AST-backed argument kinds, using an `ASTContext` cookie.
- Visible risks: formatting depends on external caller setup (`SetArgToStringFn` cookie); incorrect cookie/type pairing would break diagnostic rendering.
- Study notes: `desugarForDiagnostic` is the key “pretty but informative” hook, deciding when to show an `aka`-style desugared type.

## `sources/llvm-project/clang/include/clang/AST/ASTDumper.h`
- Purpose: declares the text AST dumper built on the generic AST traversal framework.
- Important symbols: `ASTDumper`, `dumpInvalidDeclContext`, `dumpLookups`, `dumpTemplateDeclSpecialization`, `dumpTemplateDecl`, and template/class/var template visit hooks.
- Dependencies: `ASTNodeTraverser`, `TextNodeDumper`, `SourceManager`.
- Integration role: bridges traversal and human-readable output; `TextNodeDumper` is the formatting delegate while `ASTDumper` orchestrates traversal-specific behavior.
- Risks: dumping behavior is split across traversal and delegate layers, so understanding output requires both this class and `TextNodeDumper`/`ASTNodeTraverser`.
- Study notes: constructors support either full-context dumping or reduced dumping without an `ASTContext`, which hints at multiple dump modes.

## `sources/llvm-project/clang/include/clang/AST/ASTDumperUtils.h`
- Purpose: shared utility types for AST dump formatting, especially output format selection and terminal coloring.
- Important symbols: `ASTDumpOutputFormat`, `TerminalColor`, `ASTDumpColor`, `ColorScope`.
- Dependencies: LLVM `raw_ostream`.
- Integration role: centralizes style conventions for AST dumps so dumpers can consistently color decl kinds, statements, types, source locations, values, etc.
- Visible risks: color handling is terminal-oriented; consumers that do non-terminal or structured output must avoid assuming colors are meaningful.
- Study notes: `ColorScope` is RAII-based and only acts when `ShowColors` is enabled, which keeps call sites simple and exception-safe.

## `sources/llvm-project/clang/include/clang/AST/ASTFwd.h`
- Purpose: forward declarations for the AST node graph and related classes.
- Important symbols: forward-declared `Decl` subclasses via `DeclNodes.inc`, `Stmt` subclasses via `StmtNodes.inc`, `Type` subclasses via `TypeNodes.inc`, OpenMP clauses, attrs, and a few extra AST helper classes.
- Dependencies: generated `.inc` node lists and OpenMP/attribute lists.
- Integration role: reduces compile-time coupling for headers that only need pointers/references to AST entities.
- Risks: any code needing complete types must not rely on this header alone; generated include lists mean forward declarations track node inventory indirectly.
- Study notes: this file is a good map of AST class families and generated-node taxonomy.

## `sources/llvm-project/clang/include/clang/AST/ASTImportError.h`
- Purpose: defines a typed LLVM `ErrorInfo` payload for AST import failures.
- Important symbols: `ASTImportError`, `ErrorKind` with `NameConflict`, `UnsupportedConstruct`, `Unknown`, plus `toString`, `log`, and `convertToErrorCode`.
- Dependencies: `llvm/Support/Error.h`.
- Integration role: error transport object for AST importer code, allowing structured failure propagation through LLVM’s `Error` APIs.
- Visible risks: the error taxonomy is intentionally small; many distinct import failures may collapse into `Unknown` unless extended elsewhere.
- Study notes: this file is interface-only; actual text/error-code mapping behavior is defined out of line.
