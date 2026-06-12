# Research: sources/gcc/gcc/d/expr.cc

## Purpose
Implements the main bridge from D frontend `Expression` AST nodes to GCC `tree` IR, including constant/literal handling, temporary cleanup, call lowering, array/struct operations, and many runtime-library hooks.

## Important APIs/data structures
Helper functions `binary_op`, `binop_assignment`, and `build_lambda_tree` normalize arithmetic/assignment/lambda setup. `ExprVisitor` is the core lowering engine and caches the generated `tree` in `result_` while honoring `constp_` and `literalp_`. Public entry points are `build_expr`, `build_expr_dtor`, and `build_return_dtor`.

## Control flow
`build_expr` sets `input_location`, dispatches the AST through `ExprVisitor`, then validates constant initializers when requested. Visitor methods lower each expression kind into GCC trees, often using frontend-provided `lowering` nodes for operations already rewritten during semantic analysis. `build_expr_dtor` and `build_return_dtor` wrap the result with cleanup points when temporary destructors were scheduled.

## Dependencies
Depends on frontend declarations/types from `aggregate.h`, `declaration.h`, `expression.h`, `identifier.h`, `init.h`, `module.h`, `mtype.h`, and `template.h`, and on GCC internals such as `tree.h`, `fold-const.h`, `function.h`, `stor-layout.h`, and `d-tree.h`.

## Integration points
This file is the strongest frontend-to-backend integration point in the subset. It consumes semantic annotations from expression nodes, `global.params`, type helpers from `mtype.h`, initializers via `initializerToExpression`, symbol/type builders from `d-tree.h`, and emits trees that later GCC passes gimplify and optimize.

## Risks
Many operations assume frontend rewriting has already happened and call `gcc_unreachable` otherwise, so semantic/codegen phase ordering is strict. Array/struct assignment, call lowering, nested-context handling, and constructor cleanup logic are complex and ABI-sensitive. Small mistakes here can produce wrong code rather than immediate compile failures.

## Test/build signals
Signals include successful compilation of expression-heavy code, correct destructor scheduling, correct lowering of calls/delegates/new expressions, and option-sensitive behavior such as `-fno-druntime`, assertions, and bounds checks following `global.params`.
