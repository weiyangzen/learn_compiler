# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/debug_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/debug_global.h`
Shared debug-ring layout for DMEM and DDR, including offsets, buffer size/mask, buffer modes, and the `debug_data_s`/`debug_data_ddr_s` structs. It depends on `type_support.h` and `HIVE_ISP_DDR_WORD_BYTES`; study the ring-buffer invariants because host-side dequeue/sync code assumes power-of-two sizing and layout compatibility.
