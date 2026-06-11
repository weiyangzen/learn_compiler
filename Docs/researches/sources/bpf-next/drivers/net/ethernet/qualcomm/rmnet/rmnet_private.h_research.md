# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_private.h

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_private.h`
- Purpose: small internal constants and RMNET endpoint mode definitions.
- Important symbols/config: packet/MTU/headroom defaults (`RMNET_MAX_PACKET_SIZE`, `RMNET_DFLT_PACKET_SIZE`, `RMNET_NEEDED_HEADROOM`, `RMNET_TX_QUEUE_LEN`) and mode constants `RMNET_EPMODE_VND` / `RMNET_EPMODE_BRIDGE`.
- Dependencies/integration: consumed by handlers and VND setup code.
- Risks/study notes: this is not a full private-struct header; actual `struct rmnet_priv`/`struct rmnet_port` definitions live elsewhere. `RMNET_NEEDED_HEADROOM` is only a fixed baseline; effective runtime headroom is recalculated from MAP checksum mode in `rmnet_vnd.c`.
