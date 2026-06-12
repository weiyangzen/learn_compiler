# Research: sources/gcc/gcc/gimple-range-op.cc

## Purpose
This file implements the GIMPLE-to-range-operator bridge and a large catalog of builtin-specific range operators. It lets ranger treat ordinary assignments, conditions, selected internal/builtin calls, and a few nonstandard expressions as normalized operators that support forward folding and inverse operand-range solving.

## Important APIs/Data Structures
The public entry points are `gimple_range_ssa_names`, `gimple_range_op_handler::supported_p`, the `gimple_range_op_handler` constructor, `calc_op1`, and `calc_op2`.

`gimple_range_ssa_names` extracts ranger-relevant SSA operands from supported statements or `COND_EXPR` assignments.

The constructor is the key normalization step. It recognizes:

- Standard range-op-backed `GIMPLE_ASSIGN` and `GIMPLE_COND` forms.
- Assignment peculiarities such as `ADDR_EXPR`, `MEM_REF`, and `VIEW_CONVERT_EXPR`.
- Nonstandard `WIDEN_MULT_EXPR` through `maybe_non_standard`.
- Many builtin or internal calls through `maybe_builtin_call`.

The rest of the file is largely a library of `range_operator` subclasses for builtins. Examples include constant-value predicates, sign/inf/finite/normal floating checks, `copysign`, `sqrt`, `sin`, `cos`, character-case transforms, bit-count builtins (`ffs`, `popcount`, `clz`, `ctz`, `clrsb`), UBSAN arithmetic wrappers, `strlen`, OpenACC dimension helpers, and pass-through functions inferred from function specs.

## Control Flow
When a client constructs `gimple_range_op_handler`, the constructor first tries to map the statement's tree code to a generic `range_op_handler`. If that succeeds, it extracts operands according to statement kind and installs the generic operator.

If generic handling fails, it falls back to `maybe_builtin_call` or `maybe_non_standard`. `maybe_builtin_call` switches on `combined_fn`, verifies arity and type compatibility, installs the matching builtin-specific operator, and may adjust metadata such as `m_recomputable` for cases like `__builtin_constant_p` that are unsafe to recompute. `maybe_non_standard` currently handles widened multiplies by selecting a signedness-specific operator variant.

At query time, `calc_op1` and `calc_op2` normalize undefined second-operand cases and then delegate inverse solving to the inherited `range_op_handler`.

## Dependencies
This file depends on the generic range library, floating-point MPFR support, target libm error hooks, attribute/function-spec metadata, language charset hooks, loop and scalar-evolution headers, and the broader ranger query APIs. It is one of the places where generic range logic meets target-specific and builtin-specific semantics.

## Integration Points
Every higher ranger layer uses this file indirectly:

- `gimple-range-edge.cc` relies on `supported_p` to decide whether a branch condition can drive ranges.
- `gimple-range-fold.cc` uses handlers for forward folds and inverse operand-range calculations.
- `gimple-range-gori.cc` uses them for backward solving and recomputation checks.

Because builtin-specific range operators live here, optimization precision for many library-like intrinsics depends on this file rather than on the generic fold code.

## Risks
The implementation is large and heterogeneous. Precision and soundness depend on correctly modeling target-specific floating-point error bounds, NaN/Inf behavior, character set assumptions, and function-spec metadata. Many operators intentionally return conservative `varying` results when exact reasoning is difficult.

Support is also incomplete by design. Unsupported builtins and statement forms simply never get a handler. That does not break correctness, but it can cause sudden drops in precision that are hard to diagnose unless the developer inspects dumps.

The `recomputable_p` flag is another subtle area. GORI may recompute non-exported names from their defining statements, so operators whose semantics are context-sensitive or phase-sensitive must explicitly disable recomputation, as seen for `__builtin_constant_p`.

## Test/Build Signals
This file has strong build sensitivity because it touches many GCC subsystems and target hooks. It uses assertions heavily and references bug-driven behavior such as `__builtin_constant_p` recomputation restrictions. There are no self-contained tests in the file; correctness is expected to be covered by GCC tests for builtins, floating-point optimizations, UBSAN folding, OpenACC lowering, and ranger/VRP regressions.
