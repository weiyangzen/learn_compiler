# Research: sources/binutils-gdb/elfcpp/arm.h

Source group: `group-000168-c278e6d0c953`
Grouped report: `Docs/researches/groups/group-000168-c278e6d0c953_research.md`

## `sources/binutils-gdb/elfcpp/arm.h`
- Purpose: ABI constants header for 32-bit ARM ELF relocation codes, ARM `e_flags`, and ARM EABI attribute/tag values.
- Important symbols/configuration: large `R_ARM_*` relocation enum; `EF_ARM_*` flags with helper `arm_eabi_version`; EABI float ABI flags; CPU architecture tags (`TAG_CPU_ARCH_*`); object attribute tags (`Tag_*`); attribute value enums like `AEABI_VFP_args_*`; `EXIDX_CANTUNWIND`.
- Dependencies: none beyond consumers in `elfcpp`/linker code; comments cite ARM ELF and EABI specs.
- Integration role: central metadata contract for ARM ELF parsing and emission, spanning relocations, object compatibility flags, exception index semantics, and build attributes used in ABI compatibility checks.
- Risks: heterogeneous enum content in one header means consumers must know which namespace subset they are using; some entries are deprecated/obsolete/private/reserved, so code must distinguish accepted legacy values from active ABI values.
- Study notes: this file is broader than `aarch64.h`: not just relocations but also compatibility metadata. The inline `arm_eabi_version` helper is the only executable logic.
