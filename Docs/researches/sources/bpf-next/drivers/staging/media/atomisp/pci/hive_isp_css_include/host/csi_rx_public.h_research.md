# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/csi_rx_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/csi_rx_public.h`
Host-visible CSI-RX frontend/backend API with two layers: NCI state inspection (`*_get_state`, `*_dump_state`, lane state) and DLI register load/store (`*_reg_load/store`). It depends on many controller/state/ID types from unseen headers and clearly splits FE vs BE responsibilities. Risks: raw register offsets are exposed directly, lane/state types are opaque here, and comment typos suggest this interface was lightly maintained.
