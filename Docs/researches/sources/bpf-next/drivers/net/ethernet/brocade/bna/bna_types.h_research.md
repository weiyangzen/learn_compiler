# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bna_types.h

Source group: `group-002421-b4a61ee73c9e`
Grouped report: `Docs/researches/groups/group-002421-b4a61ee73c9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bna_types.h`
- Purpose: shared type/enum contract for the BNA core. This is the central structural definition file for control objects, queue contexts, resource descriptors, callbacks, and module-global state.
- Important symbols/configuration:
  - Resource indexing enums: `bna_mod_res_req_type`, `bna_tx_res_req_type`, `bna_rx_mem_type`. These indices are consumed directly by `res_info[...]` lookups elsewhere.
  - Lifecycle/event enums for Tx/Rx/RxF FSMs and mode/status flags (`BNA_*_F_*`, `BNA_RXMODE_*`, `BNA_RSS_F_*`).
  - Queue/control structs: `bna_tcb`, `bna_txq`, `bna_rcb`, `bna_rxq`, `bna_ccb`, `bna_cq`, `bna_ib`.
  - Object/module structs: `bna_tx`, `bna_rx`, `bna_rxf`, `bna_tx_mod`, `bna_rx_mod`, `bna`, CAM modules.
  - Config structs: `bna_tx_config`, `bna_rx_config`, `bna_rss_config`, `bna_hds_config`.
- Dependencies:
  - Pulls in `cna.h`, hardware definitions, CEE/message-queue headers, and Linux list/DMA types indirectly through included headers.
  - Struct members embed firmware message structs (`bfi_enet_*`) and BFA objects, so layout depends on those headers.
- Integration role:
  - Defines the binary/layout contract used by `bna_tx_rx.c`, `bnad.c`, debugfs, ethtool, and likely other BNA modules.
  - Separates OS-private glue (`struct bnad *`, callback hooks, `priv`) from firmware-facing queue/control state.
- Risks:
  - Many structs assume “must be first” `list_head` placement for casting/list operations.
  - Changing enum order would silently break resource array indexing and queue/resource allocation.
  - Several fields are shared across interrupt, NAPI, workqueue, and control paths; concurrency assumptions are outside the type system.
- Study notes:
  - Treat this as the schema for the driver.
  - When reading other files, resolve every `res_info[index]`, `flags`, and callback through this header first.
  - `struct bna` shows ownership boundaries: firmware/port/enet modules plus Tx/Rx/CAM modules.
