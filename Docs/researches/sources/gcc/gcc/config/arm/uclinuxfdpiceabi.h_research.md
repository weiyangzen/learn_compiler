# Research: sources/gcc/gcc/config/arm/uclinuxfdpiceabi.h

## Purpose
This header specializes the ARM GNU/Linux EABI target for FDPIC on uClibc-like environments. It makes FDPIC and PIE the default, propagates `--fdpic` to the assembler, selects FDPIC linker emulation, and injects a relocation startup object when needed.

## Important APIs/data structures
- `FDPIC_CC1_SPEC`
- `TARGET_FDPIC_ASM_SPEC`
- `TARGET_FDPIC_LINKER_EMULATION`
- `SUBTARGET_EXTRA_LINK_SPEC`
- `STARTFILE_SPEC`

## Control flow
- Unless `-mno-fdpic` is passed, `FDPIC_CC1_SPEC` adds `-mfdpic` and defaults to `-fPIE` when no explicit PIC/PIE mode was chosen.
- Selects big-endian or little-endian FDPIC linker emulation from `TARGET_BIG_ENDIAN_DEFAULT`.
- Forces `-pie` for non-shared, non-relocatable outputs under FDPIC and adds `-z now`.
- Prepends `crtreloc.o` for non-shared FDPIC starts.

## Dependencies
- Depends on the Linux EABI header for `TARGET_LINKER_EMULATION` and GNU/Android startup specs.
- Requires assembler and linker support for `--fdpic` and ARM FDPIC emulations.

## Integration points
- Affects driver option synthesis, assembler invocation, linker emulation, and startup file choice for FDPIC builds.
- Hooks into the broader Linux EABI spec flow via the `FDPIC_CC1_SPEC` override.

## Risks
- Defaulting to FDPIC and PIE is invasive; unintentional application would significantly change code generation and linking.
- Static linking is explicitly unsupported in the comment, so build systems assuming `-static` availability may fail.
- Startup-object and linker-emulation mismatches would break load-time relocations.

## Test/build signals
- Driver/spec tests should verify default `-mfdpic`, `-fPIE`, `--fdpic`, `-pie`, and `crtreloc.o` behavior.
- Endian-specific linker-emulation tests are important for coverage.
