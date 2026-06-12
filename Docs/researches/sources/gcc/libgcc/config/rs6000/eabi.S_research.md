# Research: sources/gcc/libgcc/config/rs6000/eabi.S

## Purpose
Implements rs6000 EABI startup initialization, including small-data base setup and, for relocatable builds, relocation fixups for GOT, ctor/dtor, exception, and user fixup sections.

## Important APIs/data structures
- Exports `__eabi`, and under `_RELOCATABLE`, `__eabi_convert` and `__eabi_uconvert`.
- Uses linker-provided section markers from `eabi-ci.S` and `eabi-cn.S`.
- Tracks a one-time init flag at `.Linit_p`.

## Control flow
- `__eabi` guards itself with the init flag, calculates the load-time delta in relocatable builds, and conditionally walks several pointer ranges to adjust them.
- It then initializes `r13` for `.sdata/.sbss` and `r2` for `.sdata2/.sbss2` only when the relevant sections are non-empty.
- The conversion helpers iterate over pointer ranges, either rewriting every word or selectively updating user-initialized pointers.

## Dependencies
- Includes `ppc-asm.h`.
- Depends on the boundary symbols emitted by the companion EABI crt files.

## Integration points
- Central startup routine for 32-bit PowerPC EABI/SVR4 environments, especially with `-mrelocatable`.

## Risks
- Relocation logic is tightly coupled to linker section layout and GOT conventions.
- One-time initialization must remain safe even if `__eabi` is called more than once.

## Test/build signals
- Strong signals include relocatable startup tests, constructor/destructor execution, and correctness of small-data addressing through `r13`/`r2`.

