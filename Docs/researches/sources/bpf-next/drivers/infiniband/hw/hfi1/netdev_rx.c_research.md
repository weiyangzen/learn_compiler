# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/netdev_rx.c

Source group: `group-001982-b45305ce3a06`
Grouped report: `Docs/researches/groups/group-001982-b45305ce3a06_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/netdev_rx.c`
- Purpose: implements shared receive-context allocation, NAPI/IRQ setup, queue enable/disable, and xarray-backed netdev data registration for HFI1 netdev consumers.
- Important symbols:
  - `hfi1_netdev_setup_ctxt()` configures a receive context for netdev usage: receive handler map, eager buffers, tail handling, and `HFI1_RCVCTRL_*` bits.
  - `hfi1_netdev_allocate_ctxt()/deallocate_ctxt()` create/free `hfi1_ctxtdata`, set capability flags, and release IRQ/pkey/TID resources.
  - `hfi1_num_netdev_contexts()` sizes the netdev context pool from available contexts, per-node CPUs, AIP capability, and `HFI1_MAX_NETDEV_CTXTS`.
  - `hfi1_netdev_rxq_init()/deinit()` allocate per-queue state, attach NAPI to a dummy netdev, and request netdev receive IRQs.
  - `hfi1_netdev_rx_init()/destroy()` reference-count users of the shared RX pool.
  - `hfi1_alloc_rx()/free_rx()` allocate the shared `hfi1_netdev_rx` object and dummy netdev.
  - `hfi1_netdev_enable_queues()/disable_queues()` reference-count queue activation and coordinate NAPI + interrupt enable/disable under `hfi1_mutex`.
  - `hfi1_netdev_add/remove/get/get_first_data()` expose the xarray mapping used by upper layers.
- Dependencies: SDMA/verbs/hfi internals, netdevice/NAPI APIs, MSI-X helpers, context allocation helpers, and the global `hfi1_mutex`.
- Integration role: owns the actual hardware receive contexts that IPoIB devices share. `ipoib_rx.c` and `ipoib_main.c` only wrap this layer.
- Risks:
  - `hfi1_netdev_disable_queues()` uses `atomic_dec_if_positive(&rx->enabled)` and returns early on positive result; shutdown semantics depend on the exact counter transition behavior.
  - Error unwind in `hfi1_netdev_rxq_init()` is careful but complex because it mixes NAPI, IRQs, and context refs.
  - Dummy netdev/NAPI approach means receive processing is decoupled from any specific upper netdev, which can complicate tracing.
- Study notes: there are two distinct shared resources: the RX context pool (`netdevs` refcount) and temporary queue activation (`enabled` refcount). Keep them separate when following call flows.
