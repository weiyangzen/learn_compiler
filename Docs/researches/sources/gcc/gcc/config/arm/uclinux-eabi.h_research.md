# Research: sources/gcc/gcc/config/arm/uclinux-eabi.h

## Purpose
This header adapts the ARM EABI target for uClinux. It sets single-PIC-base/interworking defaults, uClinux/Linux preprocessor builtins, an `elf2flt` flavored linker spec, AAPCS-Linux ABI selection, and a Linux-style cache flush syscall sequence.

## Important APIs/data structures
- `TARGET_DEFAULT`
- `TARGET_OS_CPP_BUILTINS()`
- `SUBTARGET_EXTRA_LINK_SPEC`
- `ARM_DEFAULT_ABI`
- `CLEAR_INSN_CACHE`
- `ARM_TARGET2_DWARF_FORMAT`

## Control flow
- Forces default target flags to `MASK_SINGLE_PIC_BASE | MASK_INTERWORK`.
- Defines both BPABI and Linux/uClinux builtin macros and assertions.
- Selects linker emulation `armelf_linux_eabi` plus `-elf2flt`, `--pic-veneer`, and `--target2=abs`.
- Replaces cache flush support with a syscall sequence using `swi 0x0` and syscall number in `r7`.

## Dependencies
- Depends on BPABI macros and the broader ARM EABI target stack.
- Assumes an `elf2flt` toolchain flow and uClinux/Linux preprocessor conventions.
- Relies on Linux syscall ABI details for instruction-cache maintenance.

## Integration points
- Driver command synthesis for uClinux EABI linking.
- Front-end predefined macros for uClinux/Linux code.
- Runtime/codegen support for instruction-cache invalidation.

## Risks
- Linker spec choices here are environment-specific; mismatches with binutils `elf2flt` support would break toolchain integration.
- The explicit syscall sequence is low-level and sensitive to calling convention assumptions.
- The file mixes BPABI and Linux conventions, so include order matters.

## Test/build signals
- Specs tests should validate `-elf2flt`, emulation, and veneer/target2 flags.
- Preprocessor tests should confirm both uClinux and GNU/Linux builtins.
- Assembly/runtime checks can validate the cache flush sequence.
