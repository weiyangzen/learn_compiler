# Research: sources/gcc/libgcc/libgcc2.c

## Purpose
Houses the bulk of `libgcc` software helper routines that the compiler emits when the target lacks direct hardware or inline support. This includes trapping arithmetic, wide integer shifts/division, population-count style bit ops, `_BitInt` arithmetic, integer/FP conversions, complex arithmetic helpers, startup/constructor plumbing, cache flush helpers, and legacy support symbols.

## Important APIs/data structures
- Wide-integer helpers such as `__negdi2`, `__ashldi3`, `__lshrdi3`, `__udivmoddi4`, `__divdi3`, `__moddi3`.
- Bit operations and tables: `__clz_tab`, `__popcount_tab`, `__clz*`, `__ctz*`, `__popcount*`, `__parity*`, `__ffs*`, `__clrsb*`.
- Trapping arithmetic: `__addv*`, `__subv*`, `__mulv*`, `__negv*`, `__absv*`.
- `_BitInt` helpers `__mulbitint3` and `__divmodbitint4`.
- Integer/float conversions, `__powi*`, complex multiply/divide helpers, `__clear_cache`, `__gcc_bcmp`, `__eprintf`, constructor/destructor support via `__main`, `__do_global_ctors`, `__do_global_dtors`.
- Core packing types come from `libgcc2.h`, especially `DWunion`.

## Control flow
The file is a giant macro-selected compilation unit. Each `L_*` macro enables exactly one routine family, letting the build reuse this source to produce many objects. Most arithmetic helpers use bit-level decomposition of double-word values into `DWunion` parts and select algorithms based on target macros like `TARGET_HAS_NO_HW_DIVIDE`, normalization requirements, or available wider FP modes. Startup sections at the end wire constructor/destructor execution and EH frame registration on platforms that still rely on `__main`-style initialization.

## Dependencies
- Target configuration headers `tconfig.h`, `tsystem.h`, `coretypes.h`, `tm.h`, `libgcc_tm.h`.
- Type and ABI definitions from `libgcc2.h` and arithmetic macros from `longlong.h`.
- Optional platform APIs for Windows memory protection, stdio, `atexit`, and target cache-clearing hooks.

## Integration points
- Compiler-generated calls across integer lowering, overflow trapping, FP conversion, complex arithmetic, and startup/runtime glue.
- Makefiles such as `siditi-object.mk` compile the same source repeatedly with different `-DL<label>` flags and word sizes.
- Linked into both static and shared `libgcc` variants depending on target policy.

## Risks
- Heavy macro selection means dead code in one build may be the primary path in another; regressions can be target-specific.
- Division, `_BitInt`, and FP-conversion code are sensitive to word size, endian order, and normalization assumptions.
- Constructor/destructor support carries long compatibility baggage and platform-specific branches.

## Test/build signals
- Key build signal is successful multi-pass compilation with many `L_*` symbols and `LIBGCC2_UNITS_PER_WORD` settings.
- Runtime confidence comes from compiler torture tests for arithmetic builtins, startup/init sequencing, and ABI compatibility.
- Shared/static visibility and EH-frame behavior are controlled by target macros and object-format features.
