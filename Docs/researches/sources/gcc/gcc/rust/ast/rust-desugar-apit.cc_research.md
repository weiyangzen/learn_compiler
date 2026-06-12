# Research: sources/gcc/gcc/rust/ast/rust-desugar-apit.cc

## Purpose
`rust-desugar-apit.cc` implements desugaring for argument-position `impl Trait` types in function parameters. It rewrites `impl Trait` occurrences into synthetic generic type parameters plus, when needed, additional where-clause constraints.

## Important APIs/Data Structures
The core worker is the local `DesugarApitType` visitor. Its static `Desugar(AST::Type &)` API returns a pair consisting of a possibly replaced `AST::Type *` and a vector of synthesized `GenericParam` objects. It has specialized visitors for container types such as `TupleType`, `ArrayType`, `ReferenceType`, `RawPointerType`, `SliceType`, and `ParenthesisedType`, and the actual rewrite cases `ImplTraitType` and `ImplTraitTypeOneBound`.

`DesugarApitType::get_impl_name()` creates unique synthetic identifiers like `Impl_0`, `Impl_1`, and so on. `ApitBoundProcessor` is the second major helper; it scans trait-bound paths and generic bindings to find nested `impl Trait` occurrences inside associated type bindings, producing extra synthetic parameters and `TypeBoundWhereClauseItem` entries.

At the public pass boundary, `DesugarApit::visit(AST::Function &)` walks function parameters, runs `DesugarApitType::Desugar` on each non-`self`, non-variadic parameter type, patches the parameter type in place, and feeds synthesized generics into `ApitBoundProcessor`.

## Control Flow
The pass operates in two layers. First, `DesugarApitType` recursively traverses a parameter type. If it sees only ordinary nested types, it leaves the type pointer alone. When it reaches `ImplTraitType` or `ImplTraitTypeOneBound`, it synthesizes a `TypeParam`, constructs a replacement `TypePath` referring to that new parameter, and returns both artifacts.

Second, `ApitBoundProcessor` post-processes the synthesized parameters before attaching them to the function. This is necessary for nested cases such as associated type bindings containing `impl Trait`; it strips those nested bindings out of the original trait bound and re-expresses them as explicit where-clause constraints plus extra synthetic generic parameters.

The top-level pass is a mutating AST visitor over functions. It does not return a new function node; instead, it rewrites parameter type pointers and appends to the function’s generic parameter and where-clause collections.

## Dependencies
The implementation depends on `rust-desugar-apit.h`, `rust-ast.h`, and `rust-type.h`. The concrete types it manipulates include `Function`, `FunctionParam`, `TypeParam`, `TraitBound`, `TypePath`, `TypePathSegmentGeneric`, `GenericArgsBinding`, and `WhereClause`.

## Integration Points
This pass integrates directly with AST visitors and must run on parsed functions before later stages assume parameter types are explicit generic references. Name resolution and type checking benefit because desugared functions now carry ordinary generic parameters and where-clause items rather than argument-position `impl Trait` syntax.

The pass also interacts indirectly with later lang-item-based desugarings because those passes rely on stable type and trait representations after AST normalization.

## Risks
The implementation mutates AST nodes in place and manually transfers ownership through raw pointers and `std::unique_ptr` resets, which raises correctness risk if a replacement type does not match the expected subclass. This is most visible in casts to `TypeNoBounds *` for reference and raw-pointer inner types.

The synthetic naming strategy is process-global and monotonic. That is adequate for uniqueness inside one frontend execution, but it can complicate reproducibility expectations and debugging if pass ordering changes. The nested-bound rewrite logic in `ApitBoundProcessor` is also subtle: it both edits existing bounds and synthesizes new clauses, so omissions can easily produce under-constrained or duplicated generics.

## Test/Build Signals
Important validation cases are simple parameter `impl Trait`, nested tuple/array/reference forms, single-bound and multi-bound cases, and associated type bindings such as `impl Bar<Baz = impl Foo>`. Tests should verify not just parsing but the final generic parameter list and generated where-clause structure.

The file has many ownership-sensitive transformations but few explicit runtime checks besides `rust_assert` at entry points. Successful compilation is weaker than integration tests that inspect the transformed AST or downstream type-checking behavior.
