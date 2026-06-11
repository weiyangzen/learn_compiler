# Research: sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpdmai.c

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-dpaa2-qdma/dpdmai.c`
- Purpose: low-level Management Complex command wrappers for DPDMAI objects.
- Important symbols: `dpdmai_open/close/destroy/enable/disable/reset/get_attributes/set_rx_queue/get_rx_queue/get_tx_queue`; command/response structs like `dpdmai_cmd_queue`, `dpdmai_rsp_get_attributes`.
- Dependencies/integration: uses `mc_encode_cmd_header()`, `mc_send_command()`, little-endian packing helpers, and tokens returned by the MC firmware protocol. This is the control-plane backend for `dpaa2-qdma.c`.
- Risks/study notes: this file is protocol glue, so struct layouts and command IDs are effectively firmware ABI. The queue command struct overlays request/response fields, so callers must understand which members are valid in each direction.
