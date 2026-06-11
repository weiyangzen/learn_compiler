# Research: sources/bpf-next/drivers/hwtracing/intel_th/msu.h

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/msu.h`
- MSU register definitions and on-buffer descriptor format for multiblock tracing.
- Important symbols: `struct msc_block_desc`, `MSC_BDESC`, `DATA_IN_PAGE`, `MSC_SW_TAG_*`, `MSC_HW_TAG_*`, helper predicates `msc_data_sz()`, `msc_block_wrapped()`, `msc_block_last_written()`.
- Study note: this header defines the hardware/software buffer ABI that `msu.c` parses and relinks.
