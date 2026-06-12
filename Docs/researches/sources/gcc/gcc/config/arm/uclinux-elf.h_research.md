# Research: sources/gcc/gcc/config/arm/uclinux-elf.h

## Purpose
This header configures non-EABI ARM uClinux ELF targets. It removes PLT use, defaults to a single PIC base, defines GNU/Linux-like builtins and specs without `config/linux.h`, and adjusts link/library/startup behavior for `elf2flt`.

## Important APIs/data structures
- `NEED_PLT_RELOC`, `TARGET_DEFAULT`
- `TARGET_OS_CPP_BUILTINS`, `CPLUSPLUS_CPP_SPEC`
- `SUBTARGET_EXTRA_LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `CC1_SPEC`, `LINK_GCC_C_SEQUENCE_SPEC`, `LINK_SPEC`, `LIB_SPEC`
- `USE_LD_AS_NEEDED`, `TARGET_DEFAULT_WORD_RELOCATIONS`

## Control flow
- Disables PLT relocations entirely.
- Defines Linux/uClinux builtins directly because this target does not include `config/linux.h`.
- Forces `-elf2flt` in `LINK_SPEC` and selects uClinux startup/end files.
- Adjusts library grouping for static and non-static cases and optionally enables `--as-needed` behavior for `-lgcc_s`.

## Dependencies
- Depends on generic ARM ELF support and link-spec infrastructure.
- Assumes an `elf2flt`-based runtime/startup layout with `crt1`, `crti`, `crtbegin`, `crtend`, and `crtn`.
- Interacts with `LINK_LIBATOMIC_SPEC` and generic library sequencing.

## Integration points
- Driver specs for legacy uClinux ARM linking.
- Front-end predefined macros and C++ `_GNU_SOURCE` exposure.
- Link ordering for libgcc, libc, and libatomic.

## Risks
- The comment explicitly notes this file duplicates pieces normally supplied by Linux config headers, so drift from mainstream Linux behavior is a real maintenance risk.
- Removing PLT relocations and forcing `elf2flt` are strong environment assumptions.
- Library sequencing bugs here would surface late during link or exception-unwind paths.

## Test/build signals
- Linker/spec tests should validate `-elf2flt`, startup files, and library grouping.
- Preprocessor tests should confirm GNU/Linux/uClinux macros and `_GNU_SOURCE`.
- Exception/unwind link coverage is useful because the comment mentions libgcc unwind dependencies.
