# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bna_tx_rx.c

Source group: `group-002421-b4a61ee73c9e`
Grouped report: `Docs/researches/groups/group-002421-b4a61ee73c9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bna_tx_rx.c`
- Purpose: core BNA control-plane implementation for Rx filter (`rxf`), Rx objects, and Tx objects. It owns firmware message construction, resource sizing/initialization, and multiple FSMs that drive start/stop/fail/configure sequencing.
- Important symbols/configuration:
  - `bna_ib_coalescing_timeo_set()` updates interrupt-block doorbell state; reused by Rx/Tx coalescing and DIM.
  - Rx filter FSM states: `stopped`, `cfg_wait`, `started`, `last_resp_wait`; events `RXF_E_*`.
  - Rx FSM states: `stopped`, `start_wait`, `rxf_start_wait`, `started`, `rxf_stop_wait`, `stop_wait`, `cleanup_wait`, `failed`, `quiesce_wait`.
  - Tx FSM mirrors Rx lifecycle and adds priority/bandwidth-update handling via `TX_E_BW_UPDATE`, `prio_stop_wait`, `prio_cleanup_wait`.
  - Resource helpers: `bna_rx_res_req()`, `bna_tx_res_req()`, `bna_rx_create()/destroy()`, `bna_tx_create()/destroy()`.
  - DIM policy: `bna_rx_dim_update()` plus exported `bna_napi_dim_vector`.
- Dependencies:
  - Heavy reliance on `bna_types.h` object layouts and enum indices into `struct bna_res_info`.
  - Firmware ABI is encoded through `bfi_*` request/response structs and message IDs (`BFI_ENET_H2I_*`).
  - Uses Linux list API, byte-order helpers, and BFA FSM / work-completion infrastructure (`bfa_fsm_*`, `bfa_wc_*`, `bfa_msgq_*`).
- Integration role:
  - Sits between OS-facing `bnad.c` callbacks and firmware message queue.
  - Exposes the object lifecycle and configuration APIs that the Linux netdev glue calls when queues, multicast/VLAN state, MTU, or coalescing change.
  - Establishes DMA queue page tables and doorbells that datapath code later uses directly.
- Risks:
  - Config application is intentionally serialized one firmware operation at a time; callers must tolerate delayed convergence and callback timing.
  - Cleanup path semantics differ sharply between `BNA_HARD_CLEANUP` and `BNA_SOFT_CLEANUP`; misuse can leak programmed hardware state or skip required deletes.
  - Resource array indices are ABI-like; wrong `res_info[...]` population would corrupt queue/page-table setup.
  - Queue bookkeeping is list-heavy and stateful; multicast handle refcounting and pending/active queue transitions are easy bug surfaces.
- Study notes:
  - Read in layers: `rxf` config sequencing first, then Rx/Tx FSMs, then resource setup/creation helpers.
  - The file is also the best map for what firmware commands exist for Rx/Tx/filter control.
  - `bna_rx_res_req()` and `bna_tx_res_req()` are key for understanding the memory contract expected from the OS glue.
