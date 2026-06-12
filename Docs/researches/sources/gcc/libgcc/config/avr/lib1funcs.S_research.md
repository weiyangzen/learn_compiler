# Research: sources/gcc/libgcc/config/avr/lib1funcs.S

## Purpose
This is the AVR target’s large assembly implementation file for `libgcc` helper routines. It supplies arithmetic helpers that GCC lowers to out-of-line calls on AVR, startup/runtime fragments such as prologue and epilogue helpers, memory and flash access helpers, and bit-manipulation builtins. The file is partitioned into named text sections like `.text.libgcc.mul`, `.text.libgcc.div`, `.text.libgcc.prologue`, `.text.libgcc.builtins`, and `.text.libgcc.fmul`, which makes its role broader than “math only”.

## Important APIs/Data Structures
- Macros and ABI helpers: `DEFUN`, `ENDF`, `LABEL`, `XCALL`, `XJMP`, `XICALL`, `XIJMP`, `wmov`.
- Multiplication entry points: `__mulqi3`, `__umulqihi3`, `__mulqihi3`, `__mulhi3`, `__umulhisi3`, `__mulhisi3`, `__mulsi3`, `__mulpsi3`, `__mulsqipsi3`, `__muldi3`, `__umulsidi3`, `__mulsidi3`.
- Division/modulo entry points: `__udivmodqi4`, `__divmodqi4`, `__udivmodhi4`, `__divmodhi4`, `__udivmodpsi4`, `__divmodpsi4`, `__udivmodsi4`, `__divmodsi4`, `__udivdi3`, `__umoddi3`, `__udivmod64`, `__divdi3`, `__moddi3`.
- Integer helpers: `__adddi3`, `__subdi3`, `__cmpdi2`, `__negdi2`, `__negsi2`, shifts/rotates `__ashrdi3`, `__lshrdi3`, `__ashldi3`, `__rotldi3`.
- Runtime/startup helpers: `__prologue_saves__`, `__epilogue_restores__`, `_exit`, `__stop_program`, `_cleanup`, `__do_copy_data`, `__do_clear_bss`, `__do_global_ctors`, `__do_global_dtors`, `__tablejump2__`.
- Memory/flash helpers: `__load_3`, `__load_4`, `__xload_1..4`, `__fload_1..4`, `__strlen_memx`, `__movmemx_qi`, `__movmemx_hi`, `__movmemf_qi`, `__movmemf_hi`.
- Builtins: `__ffssi2`, `__ffshi2`, `__ctzsi2`, `__ctzhi2`, `__clzdi2`, `__clzsi2`, `__clzhi2`, `__parity*`, `__popcount*`, `__bswap*`, `__bitreverse*`.
- Floating multiply helpers: `__fmuls`, `__fmulsu`, `__fmul`, `__powisf2`.

## Control Flow
The file is organized by feature area rather than by one linear algorithm. The multiply section starts with byte and halfword routines and scales up to 64-bit multiply variants, often with internal helpers such as `__mulsi3_helper` and target-specific fast paths like `__muldi3_6`. The division section follows the same pattern: unsigned restoring-division style loops (`__udivmod*`) feed signed wrappers (`__divmod*`) that normalize signs before/after the core loop, with 64-bit division routed through `__udivmod64` and signed front ends `__divdi3_moddi3`. Later sections shift from arithmetic to runtime support: prologue/epilogue save-restore trampolines, exit/cleanup hooks, startup copy/clear/ctor/dtor passes, load/memcpy helpers for RAM, program memory, and flash, then compiler builtin helpers and fractional multiply code.

## Dependencies
- AVR architectural feature macros drive instruction selection: `__AVR_TINY__`, `__AVR_HAVE_JMP_CALL__`, `__AVR_HAVE_EIJMP_EICALL__`, `__AVR_HAVE_SPH__`.
- AVR ABI register conventions are encoded directly through register-number macros and hardwired calling conventions.
- The file includes `lib1funcs-fixed.S` at the end, so fixed-point helper coverage is split across this file and that included companion.
- Startup helpers implicitly depend on linker-defined symbols and runtime section layout for `.data`, `.bss`, constructors, and destructors.

## Integration Points
- GCC machine descriptions call many of these helpers directly when AVR code generation cannot inline the operation.
- `asm-defs`-style prologue conventions are mirrored by other AVR files; `__prologue_saves__` and `__epilogue_restores__` are referenced by convenience macros elsewhere.
- Startup symbols such as `__do_copy_data` and `__do_clear_bss` integrate with CRT/linker scripts rather than with ordinary C callers.
- The specialized text subsections allow linker placement and deduplication decisions per helper family.

## Risks
- The file is highly ABI-sensitive: register assignments, carry-flag usage, and return-value placement must stay aligned with GCC’s AVR backend expectations.
- Multiple architecture-condition branches mean a change safe for classic AVR can break tiny cores, far-call devices, or linear-address-space devices.
- Startup helpers depend on linker-defined memory layout; mismatches there would fail at boot rather than at compile time.
- Some helpers reuse internal labels and helper entry points in tightly coupled ways, so local edits can easily create subtle cross-routine regressions.

## Test/Build Signals
- The assembly is built as architecture-selected `libgcc` runtime content; its many exported `__*` symbols are the strongest build signal.
- Section naming shows intended linkage buckets: `.text.libgcc.mul`, `.div`, `.prologue`, `.builtins`, `.fmul`.
- Presence of startup routines like `__do_copy_data` and ctor/dtor walkers indicates this file participates in full CRT/runtime builds, not only arithmetic tests.
- The inclusion of `lib1funcs-fixed.S` signals that fixed-point coverage is expected during the same assembly pass.
