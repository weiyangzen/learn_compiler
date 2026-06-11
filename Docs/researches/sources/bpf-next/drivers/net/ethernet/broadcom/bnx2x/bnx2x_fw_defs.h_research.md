# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_fw_defs.h

Source group: `group-002406-2a493abd0b81`
Grouped report: `Docs/researches/groups/group-002406-2a493abd0b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_fw_defs.h`
Purpose: firmware/driver HSI constants for the bnx2x data path. It is mostly an offset-and-size catalog for storm memories plus queue/ring sizing, limits, protocol-state tags, and fixed numeric capacities used by both host driver logic and firmware layout calculations.

Important symbols/configuration: the `CSTORM_*`, `TSTORM_*`, `USTORM_*`, and `XSTORM_*` macros map logical objects to firmware RAM via `IRO[]` entries; these are the core ABI surface for status blocks, event rings, VF/PF mailboxes, and iSCSI/FCoE state. The rest of the file defines Ethernet ring geometry (`X_ETH_LOCAL_RING_SIZE`, `U_ETH_*_PER_PAGE`), queue/client limits (`ETH_MAX_RX_CLIENTS_*`, `HC_*`, `MAX_RAMRODS_PER_PORT`), congestion/DCB constants (`MAX_COS_NUMBER`, `MAX_TRAFFIC_TYPES`), and protocol-state encodings like `ETH_STATE`.

Dependencies: relies heavily on external macros/types not defined here, especially `IRO`, `PAGE_SIZE`, `STRUCT_SIZE`, `BITS_TO_BYTES`, `EVAL`, and connection-type enums/macros used in `ETH_STATE`/`TOE_STATE`/`RDMA_STATE`.

Integration role: this is the numeric contract consumed by `bnx2x_hsi.h` structure definitions and by runtime code that programs firmware/shared memory. Any code computing offsets into storm RAM or sizing descriptor chains will depend on these values matching the shipped firmware blob.

Risks: extremely ABI-sensitive. A wrong `IRO` table, page-size assumption, or `STRUCT_SIZE` definition breaks memory layout silently. Many limits are chip-generation specific (`E1`, `E1H`, `E2`) and easy to misuse if code paths are not gated correctly.

Study notes: read this as the “offset dictionary” first, then cross-reference each family of macros with the matching structures in `bnx2x_hsi.h`. The storm-prefix grouping is the main organizing principle.
