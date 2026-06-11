# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/csi_rx_rmgr.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/src/csi_rx_rmgr.h`
- Private struct definition for CSI RX LUT resource tracking.
- `isys_csi_rx_rsrc_t` contains a bitmap plus active/long/short counters; it matches the state manipulated by `csi_rx_rmgr.c`.
- Study note: the single `u32 active_table` implies a hard cap of 32 tracked entries per backend.
