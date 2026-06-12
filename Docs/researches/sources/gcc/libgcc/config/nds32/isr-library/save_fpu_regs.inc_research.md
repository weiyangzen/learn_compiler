# Research: sources/gcc/libgcc/config/nds32/isr-library/save_fpu_regs.inc

## Purpose
Provides the dispatcher macro `SAVE_FPU_REGS`, which selects the correct floating-point context save sequence for the configured NDS32 FPU profile.

## Important APIs/Data Structures
- `SAVE_FPU_REGS`: exported wrapper macro.
- `SAVE_FPU_REGS_00`, `_01`, `_02`, `_03`: profile-specific save macros chosen by compile-time configuration.
- Feature macros: `NDS32_EXT_FPU_CONFIG_0` through `NDS32_EXT_FPU_CONFIG_3`.

## Control Flow
The macro expands to exactly one profile-specific implementation based on the first defined FPU configuration macro. If no supported FPU configuration macro is defined, it expands to no instructions, meaning no floating-point state is saved.

## Dependencies
- The profile-specific save macros must already be available to the assembler.
- Build-time FPU configuration must match the actual target CPU’s register-file width.

## Integration Points
This wrapper is invoked from higher-level save macros such as `SAVE_ALL` and `SAVE_PARTIAL`. It keeps those callers independent of the exact number of floating-point registers present on the target.

## Risks
The file assumes the build system defines at most one FPU configuration macro consistently. Misconfigured builds can select the wrong save depth, which would either truncate live floating-point state or overrun the expected stack layout used by restore code.

## Test/Build Signals
The primary signal is correct macro expansion under each supported FPU configuration. End-to-end interrupt tests on FPU-enabled targets are required to validate stack sizing and round-trip preservation of floating-point state.
