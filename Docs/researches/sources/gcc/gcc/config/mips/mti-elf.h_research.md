# Research: sources/gcc/gcc/config/mips/mti-elf.h

## Purpose
This header customizes GCC driver behavior for `mips*-mti-elf` targets. Its role is narrow: redefine `DRIVER_SELF_SPECS` so the driver consistently infers ISA, ABI, floating-point, and endian defaults suitable for the MTI ELF multilib layout.

## Important APIs/data structures
- `DRIVER_SELF_SPECS`: the only substantive API in the file.
- Referenced spec fragments:
  - `MIPS_DEFAULT_ISA_LEVEL_SPEC`
  - `MIPS_ISA_LEVEL_SPEC`
  - `MIPS_ARCH_FLOAT_SPEC`
  - `MIPS_ISA_SYNCI_SPEC`
  - `MIPS_32BIT_OPTION_SPEC`
  - `MIPS_FPXX_OPTION_SPEC`
  - `BASE_DRIVER_SELF_SPECS`

## Control flow
The driver spec sequence is:
1. Inject a default ISA for the default multilib.
2. Ensure some `-mips*` option is present to simplify later spec matching.
3. Infer float mode from `-march`.
4. Infer `-msynci` from the ISA if the user did not set it.
5. Infer `-mabi=32` versus `-mabi=n32` from ISA width or `-mgp` options when no ABI was specified.
6. Infer `-mfpxx` for certain 32-bit ABI cases unless conflicting FP options or MSA were requested.
7. Force an endian option if neither `-EB` nor `-EL` was given.
8. Append the generic MIPS base driver rules.

## Dependencies
- Depends entirely on spec fragments defined in the core MIPS target headers, especially `mips.h`.
- Assumes GCC driver spec expansion semantics.
- Has no standalone executable logic or data structures.

## Integration points
- Integrates with GCC’s driver phase before cc1/as/ld invocation.
- Sits on top of the base MIPS spec layer and below any final toolchain components that consume the normalized options.
- Directly affects multilib resolution and ABI/float defaulting for MTI ELF toolchains.

## Risks
- Spec-order changes can alter which multilib is selected even when the command line looks equivalent.
- The file relies on negative conditions like “only if no ABI option is specified”; incorrect edits can override user intent.
- The `-mfpxx` inference is intentionally conditioned on the absence of MSA and other FP options, so careless changes can create invalid ABI/ISA combinations.

## Test/build signals
- Primary signals are driver-level: `gcc -###` or equivalent option expansion for representative `mips*-mti-elf` invocations should show expected inferred `-mips*`, `-mabi=*`, endian, and FP flags.
- Multilib selection and assembler/linker compatibility are downstream validation signals.
- Because the file only affects specs, regressions may compile until a wrong sysroot/library variant is selected.
