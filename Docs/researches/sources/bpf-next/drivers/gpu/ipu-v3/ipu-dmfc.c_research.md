# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-dmfc.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-dmfc.c`
- Thin wrapper for DMFC FIFO/channel configuration used by display DMA flows. It maps a few IPU channels to DMFC register fields and manages module enable refcounting.
- Important symbols are `dmfcdata[]`, `ipu_dmfc_get()`, `ipu_dmfc_enable_channel()/disable_channel()`, and `ipu_dmfc_config_wait4eot()`, which toggles end-of-transfer behavior based on FIFO depth versus line width.
- Integration role is narrow but important for display bandwidth arbitration. Risks/study notes: supported channels are fixed and sparse; `ipu_dmfc_put()` is empty, so lifetime is implicit; slot counts are preseeded only for known display channels.
