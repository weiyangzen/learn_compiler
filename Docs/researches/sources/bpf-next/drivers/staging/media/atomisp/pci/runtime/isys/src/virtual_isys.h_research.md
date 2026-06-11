# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/virtual_isys.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/virtual_isys.h`
- Tiny private header defining stream2mmio token command constants used by virtual ISYS config generation.
- `_STREAM2MMIO_CMD_TOKEN_STORE_PACKETS` and `_STREAM2MMIO_CMD_TOKEN_SYNC_FRAME` are written into `ibuf_ctrl_cfg.stream2mmio_cfg`.
- Study note: the numeric values matter as firmware/hardware command ABI.
