# Research: sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/cxgb3i.h

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/cxgb3i.h`
Purpose: small T3-specific header for host-queue sizing, tx headroom, private IPv4 helpers, CPL handler declaration, and local CPL layouts.

Important symbols/configuration:
- `CXGB3I_SCSI_HOST_QDEPTH`, `CXGB3I_MAX_LUN`, `CXGB3I_TX_HEADER_LEN`.
- `cxgb3i_get_private_ipv4addr()` / `cxgb3i_set_private_ipv4addr()` manipulate `port_info` iSCSI-private IPv4 state.
- Local CPL structs: `cpl_iscsi_hdr_norss`, `cpl_rx_data_ddp_norss`.

Dependencies:
- Expects cxgb3 networking types like `struct port_info`, `netdev_priv()`, `ETH_ALEN`, and CPL opcode/tid layouts.

Integration role:
- Provides T3-only constants and helpers used by `cxgb3i.c`.

Risks:
- The private IPv4 helpers write directly into netdev private storage; they depend on the cxgb3 `port_info` layout.
- The local CPL structs are binary-layout sensitive.

Study notes:
- `CXGB3I_TX_HEADER_LEN` explains why the driver reserves skb headroom before offloaded sends.
- The `_norss` CPL structs correspond to the receive-path parsing in `do_iscsi_hdr()`.
