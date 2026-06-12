# Research: sources/gcc/libgcc/config/arc/dp-hack.h

## Purpose
This header selects which double-precision pieces of generic `fp-bit.c` should still be compiled for ARC targets and renames some symbols for debug comparison against optimized assembly implementations.

## Important APIs/Data Structures
It defines feature-selection macros like `L_addsub_df`, `L_mul_df`, `L_div_df`, conversion/comparison selectors, and debug renames such as `#define __adddf3 __adddf3_c`.

## Control Flow
The “flow” is preprocessor-based. Depending on `ARC_OPTFPE`, hardware-feature macros, and `ARC_DP_DEBUG`, it either enables generic soft-fp implementations, disables them in favor of assembly, or enables both with renamed C fallbacks for debugging comparisons.

## Dependencies
It depends on the surrounding `fp-bit.c` build framework and on ARC feature macros like `__ARC700__`, `__ARC_FPX_QUARK__`, `__ARC_MUL64__`, and `__HS__`.

## Integration Points
This header explains why assembly files like `adddf3.S` contain optional debug wrappers that compare their result to `__adddf3_c`/`__subdf3_c`.

## Risks
The macro matrix is dense and easy to misconfigure. Debug renaming must stay synchronized with assembly wrappers or duplicate-definition/link issues will appear.

## Test/Build Signals
Useful signals are expected symbol sets for optimized versus fallback builds and, in debug mode, agreement between C and assembly double-precision helpers.
