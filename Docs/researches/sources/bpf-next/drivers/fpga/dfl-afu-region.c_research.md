# Research: sources/bpf-next/drivers/fpga/dfl-afu-region.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-afu-region.c`
- Purpose: MMIO-region bookkeeping for AFU devices.
- Important symbols: `afu_mmio_region_add()` assigns monotonically increasing file offsets, page-aligns region size for offset accounting, and increments `num_regions`; getters support lookup by index or by offset/size containment.
- Dependencies/integration: regions live in `struct dfl_afu::regions` and are consumed by `DFL_FPGA_PORT_GET_REGION_INFO` and `mmap`.
- Risks/study notes: destruction uses `devm_kfree()` on list entries but does not reset counters/list heads; callers rely on whole-device lifetime rather than reuse after destroy.
- Study notes: region `size` remains original resource size while file-offset spacing uses `PAGE_ALIGN(size)`.
