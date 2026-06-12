# Research: sources/gcc/gcc/config/rs6000/ppu_intrinsics.h

## Purpose
This header exposes PPU intrinsics for the Cell Broadband Engine / PowerPC environment using inline asm and builtins. It provides low-level access to integer, memory-ordering, cache, byte-reverse, reservation, floating-point, SPR, and rotate/mask instructions as C/C++ intrinsics.

## Important APIs/data structures
- Compile guard rejects non-PPU/non-GNU environments.
- `typedef int __V4SI __attribute__((vector_size(16)));` supports cache-control memory operands.
- Major API groups:
  - integer helpers: `__cntlzw`, `__cntlzd`, `__mulhw`, `__mulhwu`, `__mulhd`, `__mulhdu`,
  - barriers/debug no-ops: `__sync`, `__isync`, `__lwsync`, `__eieio`, `__nop`, `__db*cyc`,
  - SPR/timebase: `__mtspr`, `__mfspr`, `__mftb`,
  - cache and stream control: `__dcbf`, `__dcbz`, `__dcbst`, `__dcbt*`, `__protected_stream_*`,
  - byte-reverse loads/stores: `__lhbrx`, `__lwbrx`, `__ldbrx`, `__sthbrx`, `__stwbrx`, `__stdbrx`,
  - atomic reservation ops: `__lwarx`, `__ldarx`, `__stwcx`, `__stdcx`,
  - floating-point ops and FPSCR control: `__fabs`, `__fnabs`, `__fmadd*`, `__fsel*`, `__frsqrte`, `__mffs`, `__mtfs*`, `__setflm`,
  - rotate/mask ops: `__rld*`, `__rlwimi`, `__rlwinm`, `__rlwnm`.

## Control flow
The header is mostly inline wrappers, but several compile-time branches matter:
- `__powerpc64__` gates 64-bit multiply-high, SPR, `ldarx/stdcx`, and 64-bit rotate/mask intrinsics.
- `__mftb()` has separate 64-bit and 32-bit implementations; the 64-bit version includes a Cell hardware bug workaround loop.
- Some byte-reverse 64-bit operations emulate 64-bit behavior on 32-bit targets using paired 32-bit instructions.
- `__fabs`/`__fabsf` are renamed to avoid glibc prototype clashes before defining inline versions.

## Dependencies
- Depends on GNU C statement expressions, inline asm constraints, and PowerPC instruction mnemonics being accepted by the assembler.
- Interacts with C++ linkage through `extern "C"`.
- Relies on platform macros such as `__powerpc64__`, `__ppc__`, and `__GNUC__`.

## Integration points
- User-facing low-level intrinsic API for Cell/PPU-oriented code.
- The inline asm wrappers map almost one-to-one to ISA instructions, so this header effectively exposes backend instruction semantics at the C level.
- Can be used by performance-sensitive code that needs explicit memory, cache, or FPSCR control unavailable through portable C.

## Risks
- These intrinsics are extremely architecture-specific and can miscompile or fail to assemble on mismatched targets.
- Several operations expose raw reservation semantics, FPSCR manipulation, or cache hints; misuse can create correctness bugs that normal language abstractions would avoid.
- Some wrappers encode hardware or ABI quirks directly, such as the Cell timebase workaround and glibc `fabs` naming conflict.

## Test/build signals
- Assembly-acceptance tests and execution tests on real or accurate emulated PowerPC hardware are both important.
- 32-bit vs 64-bit coverage is necessary because many macros have split implementations.
- Tests should specifically validate reservation success flags, byte-reverse memory semantics, and FPSCR state changes.
