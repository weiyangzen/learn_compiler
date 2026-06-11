# Research: sources/bpf-next/arch/arm64/include/asm/crash_reserve.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/crash_reserve.h`
Purpose: crashkernel reservation constraints for arm64. Key symbols: `CRASH_ALIGN`, `CRASH_ADDR_LOW_MAX`, `CRASH_ADDR_HIGH_MAX`. Depends on physical-address globals/macros from elsewhere; integrates with kdump memory reservation. Risks/study: `SZ_2M` alignment matches boot protocol expectations.
