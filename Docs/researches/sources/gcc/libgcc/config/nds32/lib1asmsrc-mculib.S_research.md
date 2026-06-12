# Research: sources/gcc/libgcc/config/nds32/lib1asmsrc-mculib.S

## Purpose
This is the large NDS32 mculib assembly implementation bundle for libgcc. It supplies software floating-point helpers, integer multiply/divide/modulo helpers, 64-bit arithmetic support, float/integer conversion routines, and comparison predicates that GCC lowers to when hardware support or libc support is absent.

## Important APIs/Data Structures
Entry points are selected by `L_*` preprocessor guards and include `__addsf3`, `__subsf3`, `__adddf3`, `__subdf3`, `__mulsf3`, `__muldf3`, `__divsf3`, `__divdf3`, `__divsi3`, `__modsi3`, `__udivsi3`, `__umodsi3`, `__divdi3`, `__moddi3`, `__udivdi3`, `__umoddi3`, `__mulsi3`, `__muldi3`, conversion routines such as `__fixsfsi`, `__fixdfsi`, `__floatsisf`, `__floatdidf`, and comparison/unordered predicates such as `__cmpsf2`, `__cmpdf2`, `__unordsf2`, and `__unorddf2`. Internal dependencies visible in the file include `__clzsi2`, `__negdi2`, and `__udivmoddi4`.

## Control Flow
Each guarded block is a standalone routine. The floating-point add/sub/mul/div paths unpack sign/exponent/fraction fields, normalize denormals, align operands, perform the arithmetic core, then round and repack, with dedicated branches for zero, NaN, infinity, overflow, and underflow. Integer division/modulo uses classic shift/subtract loops, while 64-bit signed helpers normalize signs, call unsigned cores, then reapply sign. Conversion routines branch on exponent class to choose between direct shifts, saturation-style sentinel returns, and special-case handling for NaN/Inf.

## Dependencies
The file depends on NDS32 assembler syntax, calling convention, and feature macros such as `__NDS32_PERF_EXT__`, `__NDS32_ISA_V3M__`, and endianness defines. Several code paths use hardware `clz`; fallback paths call `__clzsi2`. Some 64-bit helpers are layered on other libgcc entry points rather than duplicating logic.

## Integration Points
GCC's libgcc build picks individual routines from this file by defining the relevant `L_*` symbol. The generated symbols satisfy compiler-emitted calls for soft-float, wide integer arithmetic, and comparison lowering on NDS32 mculib targets. The file also couples to unwind-free runtime environments because these routines are pure computation helpers with no libc dependency.

## Risks
The file is dense, hand-written assembly with many architecture-conditional branches, so maintenance risk is high. Correctness depends on exact ABI register usage, endianness-sensitive high/low word layout, and precise IEEE-754 edge-case handling. The large monolithic layout also makes partial edits risky because one macro guard can hide breakage until a specific multilib or builtin is enabled.

## Test/Build Signals
Useful signals are successful assembly under all relevant `L_*` selections, link resolution of libgcc soft-float and arithmetic symbols, and target-side execution tests for NaN/Inf/denormal handling, signed/unsigned divide corner cases, and 64-bit conversion boundaries. The visible fallback calls to `__clzsi2`, `__negdi2`, and `__udivmoddi4` also imply that symbol availability across the same multilib is a build-time requirement.
