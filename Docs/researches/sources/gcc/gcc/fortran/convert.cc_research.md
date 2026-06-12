# Research: sources/gcc/gcc/fortran/convert.cc

## Purpose
`convert.cc` provides the Fortran front end's `convert` entry point for converting GCC tree expressions to target tree types while translating gfortran internal representation toward GIMPLE. It also contains the local boolean/truth conversion helper.

## Important APIs and Data Structures
- `convert(tree type, tree expr)` is the exported entry point and mirrors the generic GCC conversion API expected by front-end translation code.
- `truthvalue_conversion(tree expr)` normalizes integer or boolean tree expressions to `logical_type_node`, suitable for logical negation and conditional contexts.
- It operates on GCC `tree` nodes, `TREE_CODE`, `TREE_TYPE`, `TYPE_MAIN_VARIANT`, and fold/build helpers.

## Control Flow
`convert` first returns early when the requested type is already the expression type, when either side is an error marker, or when the main type variants match and a no-op conversion is enough. It asserts that the source is not `VOID_TYPE`. It then dispatches by destination `TREE_CODE`: `VOID_TYPE` uses `CONVERT_EXPR`, `BOOLEAN_TYPE` wraps `truthvalue_conversion` in a `NOP_EXPR`, integer/pointer/real/complex/vector types delegate to GCC conversion helpers and fold the result. All other destination types are unreachable.

`truthvalue_conversion` accepts boolean and integer typed expressions. For booleans, it preserves exact `logical_type_node`, retags comparison expressions, unwraps `NOP_EXPR` operands into a logical `NOP_EXPR`, or builds a logical no-op conversion. For integers, constants fold to `logical_false_node` or `logical_true_node`; nonconstants become `expr != 0`. Other source categories are unreachable.

## Dependencies
The file includes GCC tree and folding headers plus Fortran translation headers: `tree.h`, `fold-const.h`, `convert.h`, `gfortran.h`, `trans.h`, and `trans-types.h`. It depends on generic conversion helpers such as `convert_to_integer`, `convert_to_pointer`, `convert_to_real`, `convert_to_complex`, and `convert_to_vector`.

## Integration Points
Translation code calls `convert` when a front-end expression must match a backend tree type. The boolean path integrates Fortran logical kind handling through `logical_type_node`, `logical_true_node`, and `logical_false_node`, ensuring conditional trees have the expected logical type.

## Risks
- The function assumes callers have already rejected language-illegal conversions; it implements “reasonable” tree conversions rather than Fortran semantic checking.
- Boolean conversion mutates `TREE_TYPE` on comparison expressions, which is intentional but sensitive to tree sharing assumptions.
- Unsupported source/destination categories end in `gcc_unreachable`, so new tree type categories require explicit support before callers can use them.

## Test and Build Signals
Relevant tests include conditional expressions, logical negation, integer-to-logical contexts, pointer/integer/real/complex conversions, and vector conversion lowering. Build signals include successful linkage against the generic GCC conversion helpers and no unreachable traps from unexpected tree codes.
