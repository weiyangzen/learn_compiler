# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ll2.h

Source group: `group-002619-d84bd2aecff3`
Grouped report: `Docs/researches/groups/group-002619-d84bd2aecff3_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ll2.h`
- Purpose: declares the private LL2 data model and the LL2 control/data-plane API used by the rest of the driver.
- Important symbols/configuration: connection count is fixed by `QED_MAX_NUM_OF_LL2_CONNECTIONS` with a hard split between legacy and context-based RX queue handles (`QED_MAX_NUM_OF_LEGACY_LL2_CONNS_PF`, `QED_LL2_CTX_CONN_BASE_PF`). `struct qed_ll2_rx_packet` and `struct qed_ll2_tx_packet` are the software tracking objects for firmware BDs; TX uses a flexible array `bds_set[]` sized per-connection by `tx_max_bds_per_packet`. `struct qed_ll2_rx_queue`, `struct qed_ll2_tx_queue`, and `struct qed_ll2_info` hold queue state, callbacks, doorbell metadata, and CID/queue identity.
- Dependencies: depends on QED core types from `qed.h`, HSI descriptor layouts from `qed_hsi.h`, SPQ types from `qed_sp.h`, and external/public LL2 API contracts from `linux/qed/qed_ll2_if.h`.
- Integration role: this header is the private contract between LL2 implementation and the rest of the qed core. `qed_main.c` uses the exported lifecycle helpers (`qed_ll2_alloc/setup/free`, `qed_ll2_alloc_if/dealloc_if` via the `.c` file) while protocol personalities call through `struct qed_ll2_ops`.
- Risks: the handle-space split is compile-time fixed and implicitly baked into queue-id/stat-id translation in the `.c` file, so resource-model changes are ABI-sensitive inside the driver. The TX descriptor memory comment (“variable sized `qed_ll2_tx_packet`”) means callers must preserve exact sizing logic from `struct_size()`.
- Study notes: this header is the quickest way to understand LL2 state ownership. Map each list/field here to the queue mutations in `qed_ll2.c` before reading callback paths.
