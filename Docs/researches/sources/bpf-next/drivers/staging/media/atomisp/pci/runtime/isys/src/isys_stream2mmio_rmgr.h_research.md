# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_stream2mmio_rmgr.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/isys_stream2mmio_rmgr.h`
- Private state struct for stream2mmio SID allocation.
- `isys_stream2mmio_rsrc_t` mirrors other simple allocators: bitmap plus active-count.
- Integration note: consumed by virtual ISYS channel creation.
