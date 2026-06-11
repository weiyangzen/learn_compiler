# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_cmn.h

Source group: `group-002404-553c4ca412c2`
Grouped report: `Docs/researches/groups/group-002404-553c4ca412c2_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_cmn.h`
- Purpose: shared interface header for `bnx2x_cmn.c`; declares cross-file services and provides many inline helpers/macros for ring updates, interrupt acking, queue checks, memory management, and object initialization.
- Important symbols/configuration:
  - Allocation/free helpers: `BNX2X_PCI_ALLOC`, `BNX2X_PCI_FALLOC`, `BNX2X_PCI_FREE`, `BNX2X_FREE`.
  - Lifecycle/API declarations: MCP unload helpers, queue setup, link handling, interrupts, memory allocation, chip cleanup, parity recovery, CNIC, DCBX, power state, feature changes, NAPI-facing helpers.
  - Critical inlines:
    - `bnx2x_update_rx_prod` writes Rx/CQE/SGE producers to Ustorm memory with a `wmb`.
    - `bnx2x_ack_sb`, `bnx2x_ack_int` abstract HC vs IGU interrupt blocks.
    - `bnx2x_tx_avail`, `bnx2x_tx_queue_has_work`, `bnx2x_has_rx_work` implement hot-path queue state checks.
    - `bnx2x_reuse_rx_data`, `bnx2x_clear_sge_mask_next_elems`, `bnx2x_init_sge_ring_bit_mask`, `bnx2x_set_next_page_rx_bd` manage ring reuse and page chaining.
    - `bnx2x_func_start`, `bnx2x_init_bp_objs`, `bnx2x_init_txdata`, `bnx2x_init_vlan_mac_fp_objs` encode slowpath object wiring.
- Dependencies:
  - Includes `bnx2x.h` and `bnx2x_sriov.h`, so it sits directly atop the main driver type system.
  - Uses many firmware/HW macros from included transitive headers.
- Integration role:
  - Acts as the glue layer between the common C file and the rest of the driver.
  - Moves many performance-sensitive operations inline, especially interrupt/ring bookkeeping.
  - Defines the minimal contract other `bnx2x_*` units must satisfy for common load/unload/datapath code.
- Risks:
  - Inline MMIO and barrier usage means bugs here are systemic across the driver.
  - Some macros/functions assume a surrounding `bp` variable or hot-path invariants, which can obscure call requirements.
  - Large API surface increases coupling; changing queue semantics or object lifetimes likely ripples broadly.
- Study notes:
  - Pair this header with `bnx2x_cmn.c`: most complex functions in the C file rely on the inlines here for correctness.
  - The best starting points are `bnx2x_update_rx_prod`, `bnx2x_ack_sb`, `bnx2x_tx_avail`, and `bnx2x_func_start`, since they capture core HW/FW interaction patterns.
