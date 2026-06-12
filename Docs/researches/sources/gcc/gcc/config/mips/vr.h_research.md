# Research: sources/gcc/gcc/config/mips/vr.h

## Purpose
This overlay targets NEC VR-series processors. It encodes a VR-specific default architecture policy, maps workaround flags to matching `-march` values, and defaults the ABI model to EABI with long-size handling tied to `-mgp`/`-mlong` choices.

## Important APIs/data structures
- `DEFAULT_VR_ARCH "mfix-vr4130"`: baseline workaround/architecture default.
- `MULTILIB_DEFAULTS`: combines default endian, ABI, and VR architecture.
- `DRIVER_SELF_SPECS`:
  - injects `-mfix-vr4130` unless the user already selected a VR arch/fix option,
  - makes `-mfix-vr4120` imply `-march=vr4120`,
  - makes `-mfix-vr4130` imply `-march=vr4130`,
  - infers float mode from `-march`,
  - defaults to `-mabi=eabi -mlong32`,
  - upgrades to `-mlong64` for EABI when `-mgp32` is absent,
  - removes redundant `-mgp32` under `mabi=32`,
  - appends `BASE_DRIVER_SELF_SPECS`.

## Control flow
1. Driver specs ensure one of the VR fix/arch modes is always present, primarily for assembler compatibility.
2. Fix flags backfill `-march` when users specified only the workaround option.
3. Float mode is inferred from architecture.
4. ABI and long-size defaults are injected unless the user already specified them.
5. Redundant `-mgp32` is stripped in the 32-bit ABI case to keep multilib selection clean.

## Dependencies
- Depends on core MIPS driver spec fragments and multilib infrastructure.
- Assumes `-mfix-vr4120` and `-mfix-vr4130` are meaningful to the assembler/toolchain.
- Encodes knowledge of how EABI plus GP width should map to `long` size on this target family.

## Integration points
- Driver integration for command-line normalization.
- Multilib integration through the default VR architecture choice.
- Assembler integration by guaranteeing an explicit VR architecture/fix mode.
- ABI/type-layout integration through the `-mlong32`/`-mlong64` defaults.

## Risks
- The file mixes workaround flags, architecture selection, ABI choice, and type-size policy; changing one dimension can unintentionally affect the others.
- Long-size defaults are ABI-visible and can break binary compatibility.
- Redundant-option stripping influences multilib selection, so even “cleanup” changes can alter toolchain resolution.

## Test/build signals
- `gcc -###` style traces should show injected `-mfix-vr4130` or implied `-march=vr4120/vr4130` as appropriate.
- Builds should default to `-mabi=eabi -mlong32`, switching to `-mlong64` under the encoded conditions.
- Multilib selection and assembler acceptance are the main validation signals.
