# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/pio.c

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/pio.c`
- Purpose: implements PIO send-context provisioning and runtime management: sizing, allocation, hardware programming, credit-return handling, PIO buffer allocation/release, VL-to-context mapping, and freeze/recovery flows.
- Important symbols/config: `sc_config_sizes[]` and `sc_mem_pool_config[]` define default send-context sizing policy; `init_sc_pools_and_sizes()` resolves wildcard counts/sizes into concrete credits; `sc_alloc()` programs per-context CSRs and allocates the shadow ring; `sc_buffer_alloc()`/`sc_release_update()` form the software allocator/releaser; `pio_map_init()` builds the RCU-protected VL mapping; `init_pervl_scs()` allocates VL15 and kernel contexts. Global send-control ops are exposed via `pio_send_control()`.
- Dependencies/integration: tightly coupled to chip CSRs, `struct hfi1_devdata`, QP wakeup (`hfi1_qp_wakeup()`), workqueues (`halt_work`, link bounce work), NUMA-aware DMA credit-return buffers, and driver capability flags such as `SDMA` and `EARLY_CREDIT_RETURN`. `qp.c` consumes `pio_select_send_context_*()` and waiter/wakeup behavior.
- Risks: concurrency is the main complexity. Different responsibilities are split across `sc_lock`, `alloc_lock`, `release_lock`, `credit_ctrl_lock`, and `waitlock`, with interrupt and workqueue paths mixed in. The allocator assumes callers finish a copy path that will decrement `buffers_allocated`; stalled or aborted copy sequences can affect halt/restart behavior. Timeouts in `sc_wait_for_packet_egress()` can escalate to bouncing the link.
- Study notes: the practical control path is `init_sc_pools_and_sizes()` -> `init_send_contexts()` -> `init_pervl_scs()` during bring-up, then `sc_alloc()`/`sc_enable()`/`sc_buffer_alloc()` during runtime. The RCU `pio_map` machinery is central to how service levels/VLs spread traffic across kernel send contexts.
