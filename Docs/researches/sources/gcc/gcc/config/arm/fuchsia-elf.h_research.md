# Research: sources/gcc/gcc/config/arm/fuchsia-elf.h

## Purpose
This small header adapts the ARM ELF target for Fuchsia by selecting BPABI-related builtins, the AAPCS ABI, and a DWARF target2 relocation format suitable for the platform.

## Important APIs/data structures
- `TARGET_SUB_OS_CPP_BUILTINS()`
- `ARM_DEFAULT_ABI`
- `ARM_TARGET2_DWARF_FORMAT`

## Control flow
There is no algorithmic control flow. The file simply overrides three macros:
- keeps BPABI builtins active through `TARGET_BPABI_CPP_BUILTINS`
- forces `ARM_ABI_AAPCS`
- sets target2 DWARF relocations to PC-relative indirect form

## Dependencies
- Depends on prior inclusion of headers that define `TARGET_BPABI_CPP_BUILTINS`, `ARM_ABI_AAPCS`, and DWARF encoding constants.
- Assumes the generic ARM ELF and Fuchsia target stack will provide the remaining driver and linker behavior.

## Integration points
- Participates in target preprocessor builtin selection for Fuchsia ARM builds.
- Influences ABI-sensitive front-end and debugger-facing behavior through ABI and DWARF relocation format macros.

## Risks
- Because the file is intentionally minimal, it relies heavily on surrounding configuration layers; missing or changed defaults elsewhere can have outsized effects.
- Any mismatch between Fuchsia linker expectations and `ARM_TARGET2_DWARF_FORMAT` would show up late, during unwind/debug validation.

## Test/build signals
- Preprocessor builtin and ABI macro tests are the main compile-time validation.
- DWARF/unwind tests for Fuchsia ARM targets are the best signal that the relocation format remains correct.
