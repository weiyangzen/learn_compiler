# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_stream2mmio_rmgr.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_stream2mmio_rmgr.c`
- Allocator for `stream2mmio` SID slots using per-instance bitmaps.
- `acquire` scans for a free SID below `N_STREAM2MMIO_SID_PROCS[stream2mmio]`; `release` clears the bit and decrements `num_active`.
- Study note: unlike the DMA manager, init/uninit here correctly zero the whole array.
