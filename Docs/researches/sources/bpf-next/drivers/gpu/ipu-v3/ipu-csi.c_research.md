# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-csi.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-csi.c`
- CSI front-end configuration layer for parallel, BT.656/1120, and MIPI CSI-2 capture paths. It translates media-bus formats into CSI register fields, sets timing/polarity, windowing, downsize, skip, destination, and per-VC MIPI data types.
- Key symbols are `mbus_code_to_bus_cfg()`, `fill_csi_bus_cfg()`, `ipu_csi_init_interface()`, `ipu_csi_set_bt_interlaced_codes()`, `ipu_csi_set_mipi_datatype()`, and `ipu_csi_set_dest()`. `ipu_csi_get()/put()` expose a simple exclusive-use handle.
- It depends on V4L2 media-bus/framefmt definitions and on module gating from `ipu-common.c`. Risks/study notes: interlaced BT.656 support is hard-coded to 720x480 NTSC and 720x576 PAL; unsupported bus/code combinations return `-EINVAL`; exclusivity is a single `inuse` flag rather than a refcount.
