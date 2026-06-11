# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/ibuf_ctrl_rmgr.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/ibuf_ctrl_rmgr.h`
- Private definitions for the ibuf resource manager.
- Important configuration: `MAX_IBUF_HANDLES`, `MAX_INPUT_BUFFER_SIZE`, `IBUF_ALIGN`, and structs `ibuf_handle_t` / `ibuf_rsrc_t`.
- Integration note: these constants bound the allocator used by virtual ISYS stream creation.
