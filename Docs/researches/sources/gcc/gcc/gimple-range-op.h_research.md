# Research: sources/gcc/gcc/gimple-range-op.h

## Purpose
This header declares the bridge between raw GIMPLE statements and the generic `range-op` tables. Its job is to normalize a statement into an operator plus up to two operands, expose inverse operand calculations, and identify which SSA names on a statement are relevant for ranger reasoning.

## Important APIs/Data Structures
`gimple_range_op_handler` inherits from `range_op_handler` and is the core abstraction. `supported_p` answers whether a GIMPLE statement can be handled through range-op logic. The constructor inspects the statement and populates the normalized operand slots. The public API then exposes `stmt`, `lhs`, `operand1`, `operand2`, `calc_op1`, `calc_op2`, and `recomputable_p`.

The free helper `gimple_range_ssa_names` extracts the symbolic SSA operands relevant to ranger from a statement into a caller-provided vector.

## Control Flow
Clients construct a `gimple_range_op_handler` from a `gimple *`. If the statement maps to a standard operator, builtin operator, or supported nonstandard case, the object becomes truthy and inverse/fold operations can run through the inherited `range_op_handler` interface. Otherwise callers treat the statement as unsupported and fall back to other logic.

## Dependencies
The header depends on `range-op.h` and GCC's `tree`/`gimple` types. It is a thin API surface, but it sits on top of the much larger range-operator registry implemented elsewhere.

## Integration Points
This handler is used by `fold_using_range`, GORI backward solving, edge-condition recognition, and helper utilities that need to enumerate ranger-relevant SSA names from statements. The `recomputable_p` flag is specifically consumed by GORI to decide whether a non-exported name can be recomputed cheaply from exported dependencies.

## Risks
The header shows a compressed abstraction over diverse statement kinds, so mismatches between normalized operands and actual GIMPLE semantics are a real risk. The existence of `maybe_builtin_call` and `maybe_non_standard` hooks also means support is selective rather than exhaustive; unsupported builtins quietly force callers onto weaker fallback paths.

## Test/Build Signals
As the common operator-normalization interface, this header is widely consumed by fold, edge, and GORI code. Any API or semantic change here has broad blast radius. The small surface area and absence of tests in the file imply validation happens indirectly through the many ranger features built on top of it.
