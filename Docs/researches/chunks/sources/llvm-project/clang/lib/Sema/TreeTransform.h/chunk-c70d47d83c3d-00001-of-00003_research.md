## `sources/llvm-project/clang/lib/Sema/TreeTransform.h`

This chunk defines the front half of Clang Sema’s CRTP-based semantic AST transformer, `template <typename Derived> class TreeTransform`. Its purpose is to recursively transform Clang AST nodes, then rebuild them through semantic analysis, while allowing derived transformers such as template instantiation or cloning to override individual transform/rebuild hooks.

Important symbols and mechanisms:
- `TreeTransform<Derived>` owns `Sema &SemaRef` and a `DenseMap<Decl *, Decl *> TransformedLocalDecls` for local declaration remapping.
- `UnexpandedInfo` records pack-expansion state: ellipsis location, original/current expansion counts, whether to expand, retain, or expand under forgotten substitutions.
- RAII helpers:
  - `ForgetPartiallySubstitutedPackRAII` temporarily disables pack substitution and restores partially substituted pack state.
  - `ForgetSubstitutionRAII` temporarily clears template substitution state for late pack expansion.
  - `TemporaryBase` temporarily changes diagnostic base location/entity.
- Core transform entry points include `TransformType`, `TransformStmt`, `TransformExpr`, `TransformInitializer`, `TransformExprs`, `TransformDecl`, `TransformTemplateName`, `TransformTemplateArgument`, and `TransformNestedNameSpecifierLoc`.
- CRTP dispatch is generated heavily through Clang table files:
  - `clang/AST/TypeLocNodes.def`
  - `clang/AST/StmtNodes.inc`
  - `clang/Basic/AttrList.inc`
  - `llvm/Frontend/OpenMP/OMP.inc`

Dependencies and integration:
- This header is tightly coupled to Clang AST, Sema, OpenMP, OpenACC, Objective-C, C++, SYCL, coroutine, template, and diagnostic subsystems.
- Most `Rebuild*` functions delegate directly to `Sema`, `SemaObjC`, `SemaOpenMP`, `SemaOpenACC`, or `SemaSYCL`, preserving semantic checking during transformed AST construction.
- OpenMP and OpenACC integration is explicit: many `RebuildOMP*Clause`, directive, iterator, array-section, and OpenACC construct helpers call `ActOn*` semantic builders.
- C++ integration covers casts, constructors, lambdas, coroutines, exceptions, range-for, concepts/requires-expressions, fold expressions, pack indexing, `typeid`, `uuidof`, traits, `new`/`delete`, and template argument substitution.
- Objective-C integration covers object/object-pointer types, messages, properties, ivars, boxed/array/dictionary literals, `@try`, `@catch`, `@finally`, `@throw`, synchronization, autorelease pools, and fast enumeration.

Notable behavior:
- `AlwaysRebuild()` defaults to true during variadic pack substitution to avoid AST node reuse invariants.
- `AlreadyTransformed(QualType)` defaults to only treating null types as already transformed; derived classes are expected to optimize this.
- `DropCallArgument()` drops default arguments before transforming call arguments.
- `TransformStmt` dispatches statements and routes expressions through `TransformExpr`, wrapping expression statements with `ActOnExprStmt`.
- `TransformInitializer` strips semantic wrapper nodes such as `FullExpr`, `MaterializeTemporaryExpr`, `CXXBindTemporaryExpr`, `ImplicitCastExpr`, and some initializer-list constructs before rebuilding syntactic initializer forms.
- `TransformExprs` handles expression pack expansions, including elementwise expansion, retained expansions, and default-argument dropping.
- `PreparePackForExpansion` handles template-argument pack expansions and includes special late-expansion handling for builtin template packs whose size becomes known only after substitution.
- `RebuildQualifiedType` performs address-space, pointer-auth, function/reference qualifier, and Objective-C ARC lifetime handling before calling `BuildQualifiedType`.

Risks and sharp edges:
- This file is template-heavy and macro-generated; changes can instantiate across many derived transformers and produce large compile-time or diagnostic fallout.
- Pack expansion control is subtle. Incorrect `NumExpansions`, retained expansion, or substitution-forgetting behavior can violate AST invariants or silently produce wrong template instantiations.
- Many rebuild functions intentionally re-run semantic analysis. Replacing them with direct AST construction can skip diagnostics or semantic normalization.
- `TransformInitializer` deliberately strips semantic nodes; changes here can affect initialization semantics, default arguments, lifetime extension, and list initialization.
- `RebuildMemberExpr` has special handling for unnamed fields, temporary materialization, and unevaluated `this` member access; this is a high-risk area for C++ template and dependent-context behavior.
- OpenMP/OpenACC clause rebuilds are broad and repetitive; signature drift with Sema APIs or generated clause definitions is a likely maintenance hazard.
- The visible chunk ends mid-`TransformMemberPointerType`, so member-pointer transformation details are incomplete here.

Study notes:
- Read this as a two-phase framework: `Transform*` recursively rewrites children, while `Rebuild*` semantically constructs the replacement node.
- Derived classes customize behavior by shadowing CRTP methods with matching signatures, not by virtual dispatch.
- Pack expansion handling is central to template instantiation and appears in both expression lists and template argument lists.
- Type transformation preserves source locations through `TypeLocBuilder`; many paths return the original type when unchanged unless `AlwaysRebuild()` is active.
- For ABI/binary-tooling relevance, this code affects the semantic AST that later feeds mangling, code generation, OpenMP/OpenACC lowering, C++ lambda/coroutine handling, and template instantiation correctness.
