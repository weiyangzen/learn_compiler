# Research: sources/gcc/libgcc/config/arc/lib1funcs.S

## Purpose
Acts as the master ARC libgcc assembly aggregation unit, defining low-level integer helpers directly and conditionally including many floating-point helper bodies from `config/arc/ieee-754`. It covers multiplication, division, modulo, count-leading-zeros, millicode save/restore thunks, and target-specific soft-float entry points.

## Important APIs/Data Structures
Exports many helpers including `__mulsi3`, `__umulsidi3`, `__umulsi3_highpart`, `__muldi3`, `__udivmodsi4`, `__udivsi3`, `__divsi3`, `__umodsi3`, `__modsi3`, `__clzsi2`, and the `__st_r13_to_r*`/`__ld_r13_to_r*` thunk families. Important embedded data includes the large reciprocal `.Ldivtab` used by the ARC EA `__divsi3` fast path, plus conditional inclusions of the IEEE-754 helper sources near the end of the file.

## Control Flow
Each helper is conditionally compiled according to target feature macros such as `__ARC_MUL64__`, `__ARC_MPY__`, `__ARC_EA__`, `__ARC_RF16__`, and `__ARC_BARREL_SHIFTER__`. The file alternates between direct algorithm implementations, such as shift-add multiply and restoring divide loops, and umbrella `#include` blocks that splice in specialized floating helpers chosen by architecture feature combinations.

## Dependencies
Depends on ARC target feature macros, `ieee-754/arc-ieee-754.h`, and the many included assembly helper files like `muldf3.S`, `divsf3.S`, and comparison/conversion routines. It is also coupled to ABI conventions for hidden symbols, linker-visible millicode thunks, and caller expectations about condition-code-returning compare helpers.

## Integration Points
This is the central assembly source that libgcc builds for ARC low-level runtime support. It integrates arithmetic helpers used directly by GCC code generation, soft-float helper inclusions, and prologue/epilogue millicode thunks used by ARC calling-sequence support.

## Risks
The file is highly configuration-dependent, so many code paths may be untested in a single build. Because it mixes direct implementations with textual inclusion of many external helper files, cross-variant fixes can be missed and linearly increase maintenance burden.

## Test/Build Signals
Preprocessor feature selection is the primary build signal; verifying coverage requires multiple target-feature builds. For runtime validation, tests should span integer multiply/divide/modulo helpers, clz behavior, thunk save/restore correctness, and whichever floating helper variants are selected for each architecture combination.
