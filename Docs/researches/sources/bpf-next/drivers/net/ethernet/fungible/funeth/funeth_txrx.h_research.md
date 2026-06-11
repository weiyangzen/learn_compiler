# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_txrx.h

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_txrx.h`
Purpose: shared TX/RX queue definitions, queue-state enums, datapath constants, and function prototypes for the `funeth` datapath.

Important symbols/configuration:
- Descriptor sizes:
  - `FUNETH_SQE_SIZE = 64`
  - `FUNETH_CQE_SIZE = 64`
  - `FUNETH_CQE_INFO_OFFSET`
- Derived limits:
  - `FUNETH_MAX_GL_SZ`
  - `FUNETH_TLS_SZ`
  - `FUNETH_MAX_GL_DESC`
  - `FUNETH_MAX_PKT_DESC`
- Doorbell construction:
  - `FUN_IRQ_CQ_DB(usec, pkts)`
  - `FUN_IRQ_SQ_DB(usec, pkts)`
- RX buffer geometry:
  - `FUN_RX_TAILROOM`
  - `FUN_XDP_HEADROOM`
- State enums:
  - queue: `FUN_QSTATE_DESTROYED`, `FUN_QSTATE_INIT_SW`, `FUN_QSTATE_INIT_FULL`
  - IRQ: `FUN_IRQ_INIT`, `FUN_IRQ_REQUESTED`, `FUN_IRQ_ENABLED`, `FUN_IRQ_DISABLED`
- Core structs:
  - `funeth_txq_stats`, `funeth_tx_info`, `funeth_txq`
  - `funeth_rxq_stats`, `funeth_rxbuf`, `funeth_rx_cache`, `funeth_rxq`
  - `fun_irq`
- Stats macros:
  - `FUN_QSTAT_INC`
  - `FUN_QSTAT_READ`
- Inline helpers:
  - `fun_tx_desc_addr()`
  - `fun_txq_wr_db()`
  - `fun_irq_node()`

Dependencies:
- Linux netdevice, `u64_stats_sync`, XDP.
- Firmware type names like `struct fun_eth_tx_req`, `struct fun_cqe_info`, `struct fun_dataop_gl`, `struct fun_eprq_rqbuf` must come from other internal headers.

Integration role:
- Common ABI between main driver, TX path, RX path, and tracepoints.
- Encodes queue memory layout assumptions and doorbell bit packing used throughout the driver.

Risks:
- This header is effectively the internal datapath ABI; field reordering or size changes have broad impact.
- Statistics accesses depend on `u64_stats_sync` discipline and the provided macros being used consistently.
- Queue structs pack both control and hot-path fields; cacheline placement comments indicate performance sensitivity.

Study notes:
- Treat this as the map for reading the rest of the `funeth` datapath files.
- The distinction between SW-only vs FULL init state is central to queue replacement logic.
