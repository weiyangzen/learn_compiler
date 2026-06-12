# Research: sources/gcc/libgcc/config/stormy16/lib2funcs.c

## Purpose
Collects Stormy16-specific C implementations of libgcc helper routines. Individual wrapper source files enable one helper at a time by defining a selector macro before including this file.

## Important APIs/Data Structures
- Functions: udivmodsi4, __divsi3, __modsi3, __udivsi3, __umodsi3, __ashlsi3, __ashrsi3, __lshrsi3, __popcounthi2, __parityhi2, __clzhi2, __ctzhi2, __ffshi2, __clrsbhi2, __ucmpsi2, __cmpsi2.
- Key macros/constants: ATTRIBUTE_HIDDEN, MIN_UNITS_PER_WORD, LIBGCC2_UNITS_PER_WORD, word_type.
- External helper dependencies declared here: udivmodsi4, __divsi3, __modsi3, __udivsi3, __umodsi3, __ashlsi3, __ashrsi3, __lshrsi3, __popcounthi2, __parityhi2, __clzhi2, __ctzhi2.
- Included headers: "tconfig.h", "tsystem.h", "coretypes.h", "tm.h", "libgcc_tm.h", "libgcc2.h".
- Compile-time selectors: `XSTORMY16_*` macros include only the requested helper bodies in each translation unit.

## Control Flow
Each helper body is guarded by an `XSTORMY16_*` macro. Wrapper translation units define one selector, include this file, and therefore compile exactly one entrypoint. Within each body, the logic is straightforward C fallbacks: bit-by-bit shifts, restoring-division loops, table-driven bit counts, and comparison helpers.

## Dependencies
- Direct headers: "tconfig.h", "tsystem.h", "coretypes.h", "tm.h", "libgcc_tm.h", "libgcc2.h".
- External symbols/helpers: udivmodsi4, __divsi3, __modsi3, __udivsi3, __umodsi3, __ashlsi3, __ashrsi3, __lshrsi3, __popcounthi2, __parityhi2, __clzhi2, __ctzhi2.
- Pulls target configuration and libgcc integer-mode types from `tconfig.h`, `tm.h`, `libgcc_tm.h`, and `libgcc2.h`.

## Integration Points
- Exposes libgcc/runtime entrypoints such as udivmodsi4, __divsi3, __modsi3, __udivsi3, __umodsi3, __ashlsi3, __ashrsi3, __lshrsi3, and 8 more for compiler-emitted calls or runtime startup hooks.

## Risks
- Many helpers intentionally trade speed for portability and assume selector macros are set correctly; duplicate or missing selectors would change which symbols are emitted.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: wrapper files are intentionally tiny; their presence is validated by the shared `lib2funcs.c` body compiling with each selector macro.
