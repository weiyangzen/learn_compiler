## `sources/llvm-project/clang/include/clang/AST/Decl.h`
- **Purpose:** Central declaration-model header for Clang AST. It defines the major `Decl` subclasses used to represent translation units, names, variables, functions, tags/types, fields, enums, modules/imports, blocks/captured contexts, and some HLSL-specific declarations. This is foundational AST surface area, not implementation logic.
- **Important symbols / structure:**
  - `AssociatedConstraint`, `QualifierInfo`, `EvaluatedStmt` are reusable support structs for constraints, out-of-line qualifiers/template parameter lists, and cached constant-evaluation state.
  - Root/context decls: `TranslationUnitDecl`, `ExternCContextDecl`, `TopLevelStmtDecl`, `ExportDecl`, `ImportDecl`.
  - Naming/type hierarchy: `NamedDecl` -> `ValueDecl` / `TypeDecl`; `DeclaratorDecl` adds `TypeSourceInfo`, qualifiers, and trailing requires-clause support.
  - Variable/function families: `VarDecl`, `ImplicitParamDecl`, `ParmVarDecl`, `FunctionDecl`.
  - Type/tag families: `TypedefNameDecl`, `TypedefDecl`, `TypeAliasDecl`, `TagDecl`, `EnumDecl`, `RecordDecl`, `FieldDecl`, `EnumConstantDecl`, `IndirectFieldDecl`.
  - Execution/capture nodes: `BlockDecl`, `OutlinedFunctionDecl`, `CapturedDecl`.
  - Misc/source-model nodes: `PragmaCommentDecl`, `PragmaDetectMismatchDecl`, `FileScopeAsmDecl`, `EmptyDecl`, `LabelDecl`, `NamespaceDecl`.
  - Target/language-specific nodes: `HLSLBufferDecl`, `HLSLRootSignatureDecl`.
- **Configuration / storage patterns visible here:**
  - Heavy use of `Redeclarable<T>` to model canonical/previous/most-recent declarations across redeclaration chains.
  - Aggressive memory compaction via bitfields (`VarDeclBitfields`, `ParmVarDeclBitfields`, `NonParmVarDeclBitfields`, `FunctionDeclBits`/`TagDeclBits`/`RecordDeclBits` stored partly in base classes), `PointerUnion`, `PointerIntPair`, and `TrailingObjects`.
  - Lazy AST loading/evaluation hooks appear throughout: `CreateDeserialized`, `LazyDeclStmtPtr`, cached `ODRHash`, cached linkage/visibility, cached field index, lazy defaulted/deleted function info.
- **Dependencies:** Pulls in core AST and type infrastructure (`DeclBase.h`, `DeclarationName.h`, `TypeBase.h`, `Redeclarable.h`, `APValue.h`), diagnostics/source locations, linkage/visibility/specifier enums, and LLVM ADTs/utilities. `FunctionDecl::DefaultedOrDeletedFunctionInfo` depends directly on `DeclAccessPair`. HLSL support depends on DX container / root signature headers.
- **Integration role:** This header is the schema for most semantic analysis, lookup, serialization/deserialization, codegen-facing declaration queries, constant evaluation, template instantiation bookkeeping, and ABI-relevant source modeling. The exposed query surface (`isExternC`, `hasBody`, `getTemplateSpecializationKind`, `getStorageDuration`, `getNumParams`, `getIntegerType`, `canPassInRegisters`, etc.) is what downstream Clang subsystems consume.
- **Risks / sharp edges:**
  - Many APIs rely on invariants that are easy to violate in AST construction: redeclaration chain ordering, canonical decl linkage validity, matching `DeclContext` vs lexical context, parameter index packing, and bitfield truncation.
  - Lazy state means “querying” can trigger deserialization or evaluation (`hasInitWithSideEffects`, `evaluateValue`, body accessors), so callers need to distinguish cheap predicates from expensive ones.
  - Multiple unions/pointer-tagged storages switch meaning based on bits (`VarDecl::Init`, `FunctionDecl` body vs defaulted/deleted info, `FieldDecl` init/bitwidth/VLA capture, `TagDecl` typedef-vs-qualifier info). Misinterpreting active members would corrupt AST state.
  - ABI-sensitive flags are mixed into semantic decls: storage class, TLS, inline/constexpr, multiversioning, record arg-passing restrictions, HLSL layout metadata.
- **Study notes:** Read this as a layered hierarchy:
  1. `Decl` / `DeclContext` / `Redeclarable`.
  2. `NamedDecl`, `TypeDecl`, `ValueDecl`, `DeclaratorDecl`.
  3. Concrete families (`VarDecl`, `FunctionDecl`, `TagDecl`, `RecordDecl`, `EnumDecl`).
  4. Specialized language features (templates, blocks, modules, HLSL).
  The inline helpers near the end (`Redeclarable::setPreviousDecl`, enum completeness/scoped checks, OpenMP variant mangling separator, Arm attribute queries) show the kinds of cross-header cycles this file breaks and the low-level invariants it owns.

## `sources/llvm-project/clang/include/clang/AST/DeclAccessPair.h`
- **Purpose:** Defines `DeclAccessPair`, a compact POD used to store a `NamedDecl*` together with its `AccessSpecifier`, or lazily a declaration ID plus access. It is designed for tight storage and union compatibility.
- **Important symbols / layout:**
  - `DeclAccessPair::make` stores an in-memory `NamedDecl*` plus access.
  - `DeclAccessPair::makeLazy` stores a serialized decl ID plus access.
  - `getDecl`, `getDeclID`, `getAccess`, `setDecl`, `setAccess`, `set`.
  - Internal layout uses a 64-bit packed integer:
    - low 2 bits: `AccessSpecifier`
    - 3rd bit: discriminant for decl-ID vs pointer
    - upper bits: pointer or shifted ID
- **Dependencies:** Uses `clang/Basic/Specifiers.h` for `AccessSpecifier` and LLVM endian-aware packed integral support. Forward-declares `NamedDecl`.
- **Integration role:** This is a low-level container used where AST nodes need to carry access-qualified declarations efficiently; in the provided `Decl.h` it is immediately consumed by `FunctionDecl::DefaultedOrDeletedFunctionInfo` to cache lookup results for defaulted function definitions.
- **Risks / sharp edges:**
  - Correctness depends on pointer alignment and available low bits; the file enforces this with `static_assert(alignof(DeclAccessPair) == alignof(void *))`.
  - `getDecl()` and `getDeclID()` assert on the active representation; callers must know whether they are dealing with deserialized/lazy state.
  - Raw bit-packing and `reinterpret_cast<uint64_t>` make this storage format inherently ABI- and layout-sensitive.
- **Study notes:** This header is small but important because it explains how access-qualified declaration references are stored without an extra word. When tracing AST serialization or defaulted/deleted function machinery, remember that this type may hold unresolved decl IDs rather than live pointers.
