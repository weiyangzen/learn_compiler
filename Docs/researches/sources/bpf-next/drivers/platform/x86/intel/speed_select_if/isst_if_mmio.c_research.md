# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_mmio.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/isst_if_mmio.c`
MMIO backend for Speed Select, mapping a P-unit MMIO window from PCI config values and serving aligned register reads/writes through the common IOCTL path. Important symbols are the per-device allowed ranges, `isst_if_mmio_rd_wr()`, and suspend/resume save-restore buffers; integration is PCI probe plus `ISST_IF_DEV_MMIO` callback registration. Risks/study notes: range validation only checks the overall min/max span, not holes between declared subranges, so addresses in the gap can be accessed if aligned.
