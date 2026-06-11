## `sources/llvm-project/clang/lib/Sema/TreeTransform.h`

This chunk defines many `TreeTransform<Derived>` template methods used by Clang Sema to transform AST type, statement, attribute, OpenMP, and OpenACC nodes, typically during template instantiation or dependent-code rewriting. The implementation follows CRTP: default traversal logic lives here, while semantic rebuilding and customization are delegated through `getDerived().Transform*`, `Rebuild*`, `AlwaysRebuild()`, and pack-expansion hooks.

Important symbols and flows:

- Type transformations cover arrays, vectors, matrices, address spaces, function proto/no-proto types, typedef/using/tag/dependent-name types, `auto`, template specializations, attributed types, Objective-C types, `_Atomic`, pipe, `_BitInt`, pack expansions, and pack indexing.
- Expression evaluation contexts are carefully set with `EnterExpressionEvaluationContext`, especially for constant-evaluated array bounds, vector sizes, matrix dimensions, `noexcept`, `decltype`, `typeof`, address spaces, and `_BitInt` widths.
- Function type transformation preserves source order rules: trailing return types instantiate parameters first so return types can reference parameters.
- Parameter pack handling is central: `TransformFunctionTypeParam`, `TransformFunctionTypeParams`, `TryExpandParameterPacks`, `ArgPackSubstIndexRAII`, and `ForgetPartiallySubstitutedPackRAII` manage expansion, retained expansions, and partially substituted packs.
- Exception specs are transformed through `TransformExceptionSpec`, including computed `noexcept`, dynamic exception types, and pack-expanded exception specifications.
- Statement transformations cover compound/control-flow statements, labels/goto, returns, declarations, GNU/MS asm, coroutines, Objective-C statements, C++ try/catch/range-for, SEH, and Microsoft extensions.
- OpenMP transformations rebuild executable/informational directives, enter/exit DSA blocks, transform clauses, and re-run semantic hooks through `SemaOpenMP`.
- OpenACC transformations use a local `OpenACCClauseTransform` visitor to transform clause-specific expressions/varlists and rebuild constructs through `SemaOpenACC`.

Key dependencies visible in this chunk:

- Clang AST/Sema types: `QualType`, `TypeLocBuilder`, `TypeSourceInfo`, `ExprResult`, `StmtResult`, `ParmVarDecl`, `FunctionProtoType::ExtProtoInfo`, `CXXScopeSpec`, `NestedNameSpecifierLoc`.
- Semantic services from `SemaRef` / `getSema()`: `ActOnConstantExpression`, `ActOnFinishFullExpr`, `ActOnNoexceptSpec`, `TransformCondition`, OpenMP/OpenACC semantic validation, coroutine builders, exception checking, and diagnostics.
- LLVM utilities: `SmallVector`, `ArrayRef`, `std::optional`, `llvm::zip`, `llvm::erase_if`, `llvm_unreachable`.
- Generated include tables: `clang/Basic/AttrList.inc` and `clang/Basic/OpenACCClauses.def`.

Integration role:

- This is the semantic AST rewriting backbone for Clang. It preserves source locations via `TypeLoc`/`Stmt` rebuilds while allowing derived transforms to substitute template arguments, map declarations, and re-run semantic validation.
- Rebuild functions are not just structural constructors; many call back into Sema to enforce language rules after transformation.
- OpenMP/OpenACC handling is integrated with directive-specific semantic state machines, so transforming a directive also re-enters directive regions, clause contexts, and associated-statement checks.

Risks and sharp edges:

- Many paths return null/error immediately; derived transforms must preserve these contracts or later AST construction can see invalid nodes.
- Pack expansion logic is subtle: wrong `indexAdjustment`, `NumExpansions`, or `RetainExpansion` handling can corrupt parameter indices or lose packs.
- Some transforms intentionally always rebuild, such as case/goto/return/coroutine statements, because semantic attachment or context may change.
- Several branches rely on matching `TypeLoc` layout across related types, for example array and matrix transforms; future AST layout changes could invalidate these assumptions.
- Some comments mark known gaps: ext-vector loc nesting, source locations for exception-spec pack ellipses, dependent attributed operands, and OpenMP metadirective instantiation unsupported.
- `llvm_unreachable` is used for constructs expected not to appear in dependent contexts; if parser/Sema invariants change, these become hard crashes.

Study notes:

- Read this as a template-instantiation visitor plus semantic rebuilder, not a generic AST clone.
- Track three recurring patterns: transform children, compare with old nodes or `AlwaysRebuild()`, then call `Rebuild*` and push new source-location info.
- For language extensions, note how transformation is paired with validation: OpenMP/OpenACC clauses, coroutine bodies, range-for lifetime extension, and asm operands all re-enter Sema-specific checks.
- The chunk starts mid-member-pointer transformation and ends mid-`TransformOpenACCUpdateConstruct`, so some surrounding declarations, helper defaults, and final OpenACC construct handling are not visible here.
