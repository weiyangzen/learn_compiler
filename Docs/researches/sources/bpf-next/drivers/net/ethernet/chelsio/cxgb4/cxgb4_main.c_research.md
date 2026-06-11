# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_main.c

Source group: `group-002434-6539f8699229`
Grouped report: `Docs/researches/groups/group-002434-6539f8699229_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_main.c`
Purpose: primary driver file for Chelsio T4/T5/T6 NICs. In the visible subset it covers device/module setup, firmware handshake/config, queue/interrupt provisioning, TID table management, FW event dispatch, port bring-up/down, offload capability wiring, and teardown/recovery.

Important symbols/configuration:
- Module/global controls: `msi`, `rx_dma_offset`, `select_queue`, `dbfifo_int_thresh`, `dbfifo_drain_delay`.
- FW event path: `fwevtq_handler()` dispatches CPL/FW messages, including filter completions (`filter_rpl`, `hash_filter_rpl`, `hash_del_filter_rpl`), L2T/SMT writes, and SRQ replies.
- TID infrastructure: `cxgb4_alloc_atid/free_atid`, `cxgb4_alloc_stid/free_stid`, `cxgb4_remove_tid`, `tid_init()` allocate and account for active/server/filter/hash ID spaces used by offload/filter code.
- Queue/interrupt setup: `cfg_queues()`, `setup_sge_queues()`, `setup_fw_sge_queues()`, `enable_msix()`, `request_msix_queue_irqs()`, `disable_interrupts()`.
- Init path: `adap_init0()`, `adap_init0_config()`, `adap_init1()`, `init_one()` gather FW capabilities/resources, set `ftid_base`/`nhpftids`/hash-table bounds, initialize filter/hash/offload support, and register netdevices.
- Port/netdev operations: `cxgb_open()`, `cxgb_close()`, `cxgb_set_rxmode()`, `cxgb_change_mtu()`, `cxgb_setup_tc*()`, `cxgb_udp_tunnel_*()`, plus PTP/TLS/IPsec/SR-IOV hooks in the visible code.

Dependencies/integration:
- Pulls in most driver subsystems: filter (`cxgb4_filter.h`), CLIP/L2T/SMT, TC flower/u32/mqprio/matchall, PTP, SRQ, debugfs, firmware APIs, and hardware register/value headers.
- Initializes parameters consumed by `cxgb4_filter.c`: filter base/counts, HPFILTER region, hash-filter enablement, FW `FILTER2_WR` support, active-filter/offload region availability, and CLIP availability.
- Exposes helper APIs (`cxgb4_port_viid`, `cxgb4_port_e2cchan`, TID alloc/free functions) that the filter code calls during filter programming and cleanup.

Risks:
- Initialization and teardown are large and stateful; partial-failure unwinding is complex and easy to regress.
- Capability-driven behavior is highly chip/FW/version specific; many branches depend on T4/T5/T6 differences and optional firmware params.
- Filter support is tightly coupled to broader offload/TID provisioning; incorrect resource sizing or missed `tid_init()` state can break later filter operations far from the init site.
- Doorbell recovery, EEH recovery, and async workqueue cleanup all mutate shared adapter state; race safety depends on many scattered locks/flags.

Study notes:
- For this work item, the most relevant path is: `init_one()` → `adap_init0()`/`cfg_queues()`/`tid_init()` → `setup_fw_sge_queues()` → `fwevtq_handler()`.
- When reading filter behavior, use this file to understand where `ftid_base`, `hpftid_base`, `hash_base`, queue IDs, and event queues come from.
- `cxgb4_create_server_filter()` / `cxgb4_remove_server_filter()` show another in-tree consumer of `set_filter_wr()` and `delete_filter()`, using a reserved server-filter slice inside `ftid_tab`.
