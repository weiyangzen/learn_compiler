## `sources/llvm-project/clang/lib/Sema/TypeLocBuilder.cpp`
Purpose: implementation of `clang::TypeLocBuilder`, which assembles `TypeLoc` storage bottom-up in a raw byte buffer for later emission as `TypeSourceInfo` or contextual `TypeLoc`.

Important symbols/configuration:
- `pushFullCopy(TypeLoc L)`: clones an existing full `TypeLoc` chain by walking outer-to-inner, then pushing inner-to-outer so the builder’s reverse-growing layout stays valid.
- `pushTrivial(ASTContext &, QualType, SourceLocation)`: creates a structurally correct `TypeLoc` tree with every local location initialized to the same `Loc`.
- `grow(size_t)`: reallocates buffer, preserves occupied suffix, and adjusts `Index`.
- `pushImpl(QualType, size_t, unsigned)`: core allocator/alignment routine; enforces debug-time type nesting via `LastTy`, grows capacity, manages 4/8-byte padding, updates `Index`, and returns a temporary `TypeLoc`.

Dependencies:
- Relies on `TypeLoc` APIs such as `getFullDataSize`, `getNextTypeLoc`, `getTypeLocClass`, `getLocalDataSize`, `initializeLocal`, and `getFullDataSizeForType`.
- Uses macro expansion from `clang/AST/TypeLocNodes.def` to cover all concrete `TypeLoc` subclasses without hand-written switches.
- Depends on `ASTContext` only for trivial initialization.

Integration role:
- Sits in Sema’s type-source-info construction path, bridging semantic `QualType` structure and source-location-bearing `TypeLoc` memory layout.
- Produces raw in-memory layouts that must match `TypeLoc` class expectations exactly.

Risks:
- `pushImpl` alignment/padding logic is fragile and explicitly called “a absolute mess”; subtle changes to `TypeLoc` local sizes/alignment can silently break layout.
- Heavy use of `memcpy`/`memmove` means correctness depends on exact opaque-data size/alignment contracts.
- Debug-only `LastTy` checks catch builder misuse, but release builds rely on callers being disciplined.

Study notes:
- The builder grows backward from buffer end; understanding `Index`, `NumBytesAtAlign4`, and `AtAlign8` is key.
- Read this alongside `TypeLoc` storage conventions and `TypeLocNodes.def`; the code is mostly a storage-layout engine, not semantic logic.

## `sources/llvm-project/clang/lib/Sema/TypeLocBuilder.h`
Purpose: declaration of `TypeLocBuilder`, a non-copyable helper that accumulates `TypeLoc` data in temporary storage and materializes it into AST-owned memory.

Important symbols/configuration:
- Storage model: `Buffer`, `Capacity`, `Index`, inline small-buffer `InlineBuffer`, and alignment bookkeeping `NumBytesAtAlign4` / `AtAlign8`.
- `InlineCapacity = 8 * sizeof(SourceLocation)`: small-buffer optimization sized for common short type-location chains.
- `BufferMaxAlignment = alignof(void *)`: hard upper bound assumed by the implementation.
- Public API:
  - `reserve`, `clear`, `TypeWasModifiedSafely`
  - `pushFullCopy`, `pushTrivial`, `pushTypeSpec`, templated `push<TyLocType>`
  - `getTypeSourceInfo`, `getTypeLocInContext`
- Private helpers: `pushImpl`, `grow`, `getTemporaryTypeLoc`.

Dependencies:
- Includes `clang/AST/ASTContext.h` and `clang/AST/TypeLoc.h`.
- Exposes `TypeSpecTypeLoc`, `TypeSourceInfo`, `QualType`, `SourceLocation`, so it is tightly coupled to Clang AST internals.

Integration role:
- Provides the reusable abstraction Sema code uses when constructing location-aware types incrementally.
- Converts transient builder storage into ASTContext-owned allocations via `CreateTypeSourceInfo` or `Allocate`.

Risks:
- Temporary `TypeLoc` values returned by `push` / `getTemporaryTypeLoc` are invalidated by later pushes; misuse would be easy for future callers.
- Assumes all relevant local alignments fit within pointer alignment and current 4/8-byte special casing in the `.cpp`.
- `reserve` grows exactly to request, while `pushImpl` doubles capacity; mixed policies may matter for allocation behavior.

Study notes:
- The debug contract around `LastTy` explains the required push order: callers build from inner type outward.
- `clear()` resets state but does not release heap capacity; this is optimized for reuse, not shrinking.

## `sources/llvm-project/clang/lib/Sema/UsedDeclVisitor.h`
Purpose: CRTP visitor for walking statements/expressions and reporting declarations that are ODR-used.

Important symbols/configuration:
- `template <class Derived> class UsedDeclVisitor : public EvaluatedExprVisitor<Derived>`.
- Holds `Sema &S` for semantic queries such as `LookupDestructor` and base-element-type extraction.
- Dispatch points:
  - `VisitDeclRefExpr`, `VisitMemberExpr`: report referenced `FunctionDecl` / `VarDecl`.
  - `VisitCapturedStmt`, `VisitCXXBindTemporaryExpr`, `VisitCXXNewExpr`, `VisitCXXDeleteExpr`, `VisitCXXConstructExpr`, `VisitCXXDefaultArgExpr`, `VisitCXXDefaultInitExpr`, `VisitInitListExpr`.
- Extension hook: `Derived::visitUsedDecl(SourceLocation, Decl *)` is expected; base fallback `visitUsedDecl` only recurses into `CapturedDecl` / `BlockDecl` bodies.

Dependencies:
- Built on `clang::EvaluatedExprVisitor`.
- Includes `clang/Sema/SemaInternal.h`, so it is an internal Sema helper rather than public AST traversal API.
- Uses AST node classes for C++, blocks, captures, constructors, temporaries, and initializer forms.

Integration role:
- Encapsulates the “what counts as used during evaluation/walk” rules so Sema-side consumers can implement custom handling by supplying `visitUsedDecl`.
- Important for ODR-use tracking and follow-on actions like instantiation or marking declarations referenced.

Risks:
- Only explicitly treats `FunctionDecl` and `VarDecl` in several visitors; any future declaration categories needing ODR-use treatment require code updates.
- `VisitCXXDeleteExpr` conditionally looks up destructors only for complete or currently-defined records, so incomplete-type behavior is intentionally conservative.
- Base `visitUsedDecl` is not a general handler; derived classes must provide meaningful behavior or most use notifications do nothing beyond block/capture recursion.

Study notes:
- `VisitMemberExpr` manually visits the base after handling the member, rather than delegating directly, to ensure the member decl is reported first.
- This file is small but policy-dense: it documents exactly which AST constructs Sema considers to imply “used decl” edges here.

## `sources/llvm-project/clang/lib/Serialization/ASTCommon.cpp`
Purpose: shared serialization-side utilities used by both AST reader and writer: builtin-type indexing, selector hashing, definitive-decl-context lookup, redeclarability classification, and anonymous-decl numbering policy.

Important symbols/configuration:
- `ASTDeserializationListener::~ASTDeserializationListener()`: out-of-line dtor to anchor vtable.
- `serialization::TypeIdxFromBuiltin(const BuiltinType *)`: maps every `BuiltinType::Kind` to a serialized predefined type ID, including macro-generated OpenCL/AArch64/PPC/RISCV/Wasm/AMDGPU/HLSL cases.
- `serialization::ComputeHash(Selector)`: DJB hash across selector slots; zero-arg selectors still hash one slot path.
- `serialization::getDefinitiveDeclContext(const DeclContext *)`: returns the single authoritative decl context when one exists, otherwise `nullptr`.
- `serialization::isRedeclarableDeclKind(unsigned)`: exhaustive switch over `Decl::Kind`.
- `serialization::needsAnonymousDeclarationNumber(const NamedDecl *)`: decides when serialization must assign stable numeric identities to otherwise non-name-matchable declarations.

Dependencies:
- Pulls in C++ and ObjC decl headers, identifier hashing support, deserialization listener, and `llvm::djbHash`.
- Macro includes from Clang builtin-type definition tables are part of the ABI-ish serialization mapping surface.

Integration role:
- Centralizes logic that must stay reader/writer consistent; mismatches here would corrupt AST file interoperability.
- `TypeIdxFromBuiltin` is especially serialization-format-sensitive because predefined IDs are persistent encoding choices.

Risks:
- Exhaustive switches are maintenance hot spots: adding new `BuiltinType::Kind` or `Decl::Kind` requires updating this file or risking missing serialization support / `llvm_unreachable`.
- `getDefinitiveDeclContext` intentionally returns `nullptr` for several multi-definition or awkward cases; callers must handle fallback paths.
- Anonymous-numbering heuristics depend on lexical context and template/friend/block-scope subtleties; behavior changes can affect module/PCH stability.

Study notes:
- The macro-expanded builtin mappings are worth reviewing against `ASTBitCodes` predefined IDs; this is a compatibility boundary.
- `needsAnonymousDeclarationNumber` captures several serialization identity edge cases: dependent friend decls, static locals, unnamed members, and block-local tags/blocks.

## `sources/llvm-project/clang/lib/Serialization/ASTCommon.h`
Purpose: header for serialization utilities shared between AST reading and writing, plus lightweight inline helpers used by both sides.

Important symbols/configuration:
- `enum class DeclUpdateKind`: serialized/update event taxonomy for declaration state changes such as implicit members, definitions, instantiations, destructor resolution, mangling numbers, OpenMP markings, and export state.
- Function declarations for `TypeIdxFromBuiltin`, `ComputeHash`, `getDefinitiveDeclContext`, `isRedeclarableDeclKind`, `needsAnonymousDeclarationNumber`.
- `numberAnonymousDeclsWithin(const DeclContext *, Fn)`: template helper that iterates lexical decls, unwraps `FriendDecl` to its inner declaration, filters through `needsAnonymousDeclarationNumber`, and assigns dense indices.
- `isPartOfPerModuleInitializer(const Decl *)`: inline policy for whether eager AST consumer delivery is handled by per-module initialization, with special casing for `ImportDecl` and non-instantiated `VarDecl`.

Dependencies:
- Includes AST context/friend decl support, LLVM basics, and `ASTBitCodes.h`, tying this header directly to the serialization bitcode layer.
- Template helper depends on `DeclContext::decls()` lexical ordering.

Integration role:
- Defines shared classification APIs so AST reader and writer encode/decode declaration identity and update semantics consistently.
- `DeclUpdateKind` is a compact cross-component protocol enum; consumers must preserve ordering/meaning.

Risks:
- Changes to `DeclUpdateKind` likely affect serialized update streams; compatibility implications are high even though not shown here.
- `numberAnonymousDeclsWithin` uses lexical declaration order, so upstream ordering instability could perturb numbering.
- `isPartOfPerModuleInitializer` embeds policy in a header inline; behavior changes affect both serialization sides immediately.

Study notes:
- This header is mostly policy surface, while `ASTCommon.cpp` contains the heavy classification logic.
- The friend-unwrapping in `numberAnonymousDeclsWithin` is easy to miss but important for stable numbering semantics.
