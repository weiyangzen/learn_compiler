# Research: sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/cxgb4i.h

Source group: `group-003194-c39c8b881c22`
Grouped report: `Docs/researches/groups/group-003194-c39c8b881c22_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/cxgb4i.h`
Purpose: Small cxgb4i-local header defining queue/connection limits and transmit headroom requirements.

Important symbols/configuration:
- `CXGB4I_SCSI_HOST_QDEPTH`, `CXGB4I_MAX_CONN`, `CXGB4I_MAX_TARGET`, `CXGB4I_MAX_LUN`.
- `CXGB4I_TX_HEADER_LEN`: required skb TX headroom for a Chelsio offload WR plus opaque SGE metadata.
- `T5_ISS_VALID`: chip-specific bit used when building T5/T6 active-open requests.

Dependencies:
- Relies on firmware/CPL structure sizes such as `struct fw_ofld_tx_data_wr` and `struct sge_opaque_hdr` being visible from cxgb4 headers.

Integration role:
- Supplies constants consumed by `cxgb4i.c` when sizing host queues, per-adapter limits, and skb reservations.

Risks:
- `CXGB4I_TX_HEADER_LEN` is effectively a binary-interface assumption between this driver and the firmware/SGE layout; structure size drift would affect skb headroom correctness.

Study notes:
- This header is intentionally minimal; most reusable interfaces live in `libcxgbi.h`.
