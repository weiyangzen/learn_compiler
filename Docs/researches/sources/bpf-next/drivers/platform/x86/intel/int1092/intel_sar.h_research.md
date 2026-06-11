# Research: sources/bpf-next/drivers/platform/x86/intel/int1092/intel_sar.h

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int1092/intel_sar.h`
- Purpose: shared constants and data structures for the Intel SAR driver.
- Important symbols: DSM command IDs, UUID, bounds (`MAX_DEV_MODES`, `MAX_REGULATORY`), structs describing per-mode SAR tables and driver context.
- Dependencies/integration: consumed by `intel_sar.c`.
- Risks/study notes: `supported_data` is defined in the context but not used in the visible implementation.
