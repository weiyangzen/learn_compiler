## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_rx.h`
- Purpose: RX-side DPMAIF interface contract. Defines the DL PIT descriptor layout (`struct dpmaif_pit`), bitfields for payload/message PIT entries, and exported RX/BAT lifecycle APIs.
- Important symbols: `NETIF_MASK`, `PKT_TYPE_IP4/IP6`; PD PIT fields (`PD_PIT_DATA_LEN`, `PD_PIT_BUFFER_ID`, `PD_PIT_CONT`); MSG PIT fields for network type/channel/checksum/hash/flow metadata; APIs like `t7xx_dpmaif_rxq_init()`, `t7xx_dpmaif_rx_buf_alloc()`, `t7xx_dpmaif_napi_rx_poll()`.
- Dependencies/integration: Pulls queue/control types from `t7xx_hif_dpmaif.h`; this header is the ABI map shared by RX implementation and upper netdev code (`t7xx_netdev.c` consumes `PKT_TYPE_IP6` and NAPI poll entrypoint).
- Risks/study notes: Bitfield definitions are hardware-coupled and endian-sensitive (`__le32` everywhere). Study alongside the RX implementation and `t7xx_reg.h` to see how PIT producer/consumer indices and BAT ownership are programmed.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_tx.c`
- Purpose: DPMAIF TX datapath implementation. It queues SKBs, maps payloads for DMA, builds DRB rings, pushes descriptor counts to hardware, and reclaims completed TX buffers from IRQ/workqueue context.
- Important symbols: `DPMAIF_DRB_LIST_LEN` fixed ring size; descriptor helpers `t7xx_setup_msg_drb()`, `t7xx_setup_payload_drb()`, `t7xx_record_drb_skb()`; producer path `t7xx_dpmaif_tx_send_skb()` -> TX thread -> `t7xx_do_tx_hw_push()` -> `t7xx_dpmaif_add_skb_to_ring()`; completion path `t7xx_dpmaif_irq_tx_done()` -> `t7xx_dpmaif_tx_done()` -> `t7xx_dpmaif_tx_release()`.
- Dependencies/integration: Uses DPMAIF HW helpers from `t7xx_dpmaif.h`/`t7xx_hif_dpmaif.h`, PCI PM/sleep gating from `t7xx_pci.h`, runtime PM, workqueues, and net/core SKB APIs. `callbacks->state_notify()` connects back into `t7xx_netdev.c` for queue wake/stop.
- Risks: Concurrency is nontrivial: ring indices are touched from TX thread, IRQ work, and stop/clear paths; correctness depends on spinlocks plus atomics (`tx_budget`, `tx_processing`). `t7xx_dpmaif_tx_stop()` busy-waits without sleep, and the unmap rollback path restores `drb_wr_idx` without the same locking discipline used on the fast path.
- Study notes: Read as three loops: enqueue to `tx_skb_head`, burst-drain into DRBs, then release on UL done IRQ. The message DRB precedes payload DRBs for each packet.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_tx.h`
- Purpose: TX-side DPMAIF descriptor definitions and exported TX control API.
- Important symbols: `struct dpmaif_drb` hardware descriptor, `DRB_HDR_*` and `DRB_MSG_*` bitfields, `struct dpmaif_drb_skb` software bookkeeping for DMA address/SKB/flags, `DPMAIF_TX_DEFAULT_QUEUE`.
- Dependencies/integration: Shared by TX implementation and upper netdev layer; depends on `t7xx_hif_dpmaif.h` for queue/control types and Linux DMA/SKB types.
- Risks/study notes: `dpmaif_drb_skb.index` is a 13-bit field, matching the current 6144-entry ring but tightly coupled to `DPMAIF_DRB_LIST_LEN`. Any ring-size growth must recheck this packing.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_mhccif.c`
- Purpose: MHCCIF interrupt controller handling between host and modem. Sets up threaded IRQ callbacks, masks/unmasks software interrupt bits, clears interrupt levels, and triggers host-to-device software interrupts.
- Important symbols: `D2H_INT_SR_ACK` aggregate ack mask; `t7xx_mhccif_isr_thread()` handles PM-related completions and delegates modem events to `t7xx_pci_mhccif_isr()`; `t7xx_mhccif_h2d_swint_trigger()` writes `REG_RC2EP_SW_BSY` and `REG_RC2EP_SW_TCHNUM`.
- Dependencies/integration: Tied to PCIe MAC interrupt control (`t7xx_pcie_mac_*`), PM completions stored in `struct t7xx_pci_dev`, and higher-level modem event handling in `t7xx_modem_ops.c`.
- Risks/study notes: Ordering matters: the code explicitly clears L2 then L1 and re-reads status to flush writes. ASPM low-power registers are manipulated in the ISR thread, so this file is part of the PM critical path, not just event delivery.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_mhccif.h`
- Purpose: MHCCIF public constants and API declarations.
- Important symbols: `D2H_SW_INT_MASK` selects exception, port-enum, and async-handshake bits that the modem ISR logic cares about; exports mask/set/get/init/read/trigger helpers.
- Dependencies/integration: Includes `t7xx_pci.h` and `t7xx_reg.h`; consumers are PCI/modem state-management code.
- Risks/study notes: `D2H_SW_INT_MASK` is intentionally narrower than all MHCCIF bits; PM acks are handled elsewhere, so readers should not assume it represents every valid D2H interrupt source.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_modem_ops.c`
- Purpose: High-level modem lifecycle and handshake engine above PCIe/MHCCIF/CLDMA. Handles exception flow, boot/runtime feature handshake, resets, workqueue-driven HS2 processing, and overall modem init/exit.
- Important symbols: `t7xx_pci_mhccif_isr()` routes MHCCIF bits into FSM commands/events; `struct feature_query` and `struct mtk_runtime_feature` exchange HS1/HS3 runtime capability data; `t7xx_md_exception_handshake()` sequences exception stages; `t7xx_md_init()/t7xx_md_exit()/t7xx_md_reset()` own subsystem startup/teardown.
- Dependencies/integration: Sits at the center of the t7xx stack: CLDMA, port proxy, netdev (`t7xx_ccmni_init()`), FSM (`t7xx_state_monitor`), PCI reset/reprobe, MHCCIF, and ACPI or FLR/PLDR reset paths.
- Risks: Handshake/event logic mixes workqueues, spinlocks, and event lists; a lost event or stale `exp_id` bit can stall boot. `t7xx_prepare_device_rt_data()` computes `rt_data_len` only for features not marked `MUST_BE_SUPPORTED`; that is protocol-specific and worth rechecking against firmware expectations.
- Study notes: The control flow is: PCI/MHCCIF interrupt -> FSM state change/workqueue -> HS1 query (`CTL_ID_HS1_MSG`) -> HS2 event parsing -> HS3 reply -> `ready=true`. Exception recovery reuses separate CLDMA stop/reset/start phases.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_modem_ops.h`
- Purpose: Shared modem state/types for lifecycle, handshake, and reset control.
- Important symbols: `FEATURE_COUNT`, `enum hif_ex_stage`, `struct mtk_runtime_feature`, `struct t7xx_sys_info`, `struct t7xx_modem`, `enum reset_type`.
- Dependencies/integration: Bridges CLDMA (`t7xx_hif_cldma.h`) with PCI device state (`t7xx_pci.h`). `struct t7xx_modem` is the hub object referenced by FSM, port proxy, CLDMA, and netdev code.
- Risks/study notes: `feature_set[FEATURE_COUNT]` is raw per-feature policy state, not parsed metadata. `exp_id` is an accumulated bitmask guarded by `exp_lock`, so readers should treat it as stateful, not a single interrupt snapshot.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_netdev.c`
- Purpose: WWAN netdev/CCMNI integration for packet data. Registers WWAN ops, manages NAPI over shared DPMAIF RX queues, translates modem state transitions into netdev start/stop behavior, and forwards SKBs between DPMAIF and net devices.
- Important symbols: `t7xx_ccmni_open()/close()/start_xmit()`, NAPI control helpers, WWAN ops (`ccmni_wwan_ops`), modem-state notifier callback `t7xx_ccmni_md_state_callback()`, RX delivery `t7xx_ccmni_recv_skb()`, TX queue notifications `t7xx_ccmni_queue_state_notify()`.
- Dependencies/integration: Uses DPMAIF TX/RX APIs, WWAN core `wwan_register_ops()`, FSM notifier registration, runtime PM, and `T7XX_SKB_CB` metadata supplied by the lower datapath.
- Risks: Queue-state callbacks assume at least `ccmni_inst[0]` exists before manipulating TX queues; the code guards this in `t7xx_ccmni_queue_state_notify()` but `*_tx_*_notify()` themselves dereference that slot directly. NAPI enable path increments PM usage before `napi_schedule()`, so poll completion must balance it correctly in unseen RX code.
- Study notes: The data path is `start_xmit` -> `t7xx_dpmaif_tx_send_skb`; receive is DPMAIF NAPI poll -> callback `recv_skb` -> protocol set from `rx_pkt_type` -> `napi_gro_receive`.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_netdev.h`
- Purpose: Netdev-side control structures and configuration constants for CCMNI/DPMAIF integration.
- Important symbols: `NIC_DEV_MAX`, `NIC_DEV_DEFAULT`, `NIC_NAPI_POLL_BUDGET`, `struct t7xx_ccmni`, `struct t7xx_ccmni_ctrl`.
- Dependencies/integration: Pulls in DPMAIF control types and FSM notifier type; `t7xx_ccmni_ctrl` stores both DPMAIF callbacks and WWAN/FSM bookkeeping.
- Risks/study notes: `ccmni_inst` supports up to 21 interfaces, but default registration count is 2; dynamic WWAN link creation is expected to fill only a subset.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pci.c`
- Purpose: PCI driver entrypoint for the t7xx modem. Owns BAR mapping, DMA mask setup, sysfs knobs, MSI-X setup, suspend/resume/runtime PM, reset/reprobe flow, and module registration.
- Important symbols: sysfs attrs `t7xx_mode` and `t7xx_debug_ports`; PM state machine (`__t7xx_pci_pm_suspend()`, `__t7xx_pci_pm_resume()`); IRQ setup (`t7xx_setup_msix()`, `t7xx_request_irq()`); probe/remove hooks and supported PCI IDs.
- Dependencies/integration: Integrates almost every subsystem: modem ops init/exit, MHCCIF, PCIe MAC ATR/MSI-X programming, state monitor via reprobe, and per-module PM entity callbacks registered by datapath components.
- Risks: Suspend/resume branches on several hardware resume-state values and can enter reprobe, exception, or normal-resume paths; this is a fragile area. `t7xx_mode_store()` uses `sysfs_match_string()` directly on input and accepts only exact strings from `t7xx_mode_names`.
- Study notes: Two levels of PM exist: generic Linux PM and modem-specific H2D/D2H suspend/resume acks over MHCCIF. The sysfs mode knob is operational, not informational only: writing `reset` or `fastboot_switching` triggers device actions.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pci.h`
- Purpose: Shared PCI device object and PM-entity registration API.
- Important symbols: `struct t7xx_addr_base`, `struct t7xx_pci_dev`, `enum t7xx_mode`, `struct md_pm_entity`, `enum t7xx_pm_id`.
- Dependencies/integration: Central type included by most t7xx files; gives access to BAR-derived base addresses, interrupt vectors, modem pointer, CCMNI controller, PM completions, and mode/debug state.
- Risks/study notes: `t7xx_pci_dev` aggregates many lifetimes. `sleep_disable_count` is a plain counter protected by `md_pm_lock`; matching disable/enable calls must stay balanced across all call sites.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pcie_mac.c`
- Purpose: Low-level PCIe MAC programming: ATR address-translation setup, global interrupt enable/disable, MSI-X mask/status operations, and IRQ-count programming.
- Important symbols: `t7xx_pcie_mac_atr_init()` programs RC-to-device register and EP-to-host DMA windows; `t7xx_pcie_mac_clear_int()/set_int()/clear_int_status()` manipulate MSI-X mask/status registers; `t7xx_pcie_set_mac_msix_cfg()` encodes vector count.
- Dependencies/integration: Consumes register definitions from `t7xx_reg.h` and device context from `t7xx_pci.h`; called during probe, resume, reprobe, and interrupt init.
- Risks: ATR setup is alignment-sensitive and uses raw hardware encoding (`atr_size = __ffs64(size) - 1`), so register constants and region sizes must remain power-of-two correct. Transparent DMA mappings for EP access are hardware-specific assumptions.
- Study notes: This file is the boundary where Linux PCI resources become modem-visible physical windows.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pcie_mac.h`
- Purpose: Thin public interface for PCIe MAC helpers.
- Important symbols: `IREG_BASE(t7xx_dev)` accessor macro and declarations for ATR and interrupt helpers.
- Dependencies/integration: Included widely by PCI, MHCCIF, modem, and FSM code that need direct PCIe MAC register access.
- Risks/study notes: `IREG_BASE` expands straight into `pcie_mac_ireg_base`; callers assume BAR mapping and device probe initialization already succeeded.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port.h`
- Purpose: Abstract port model for CLDMA-multiplexed control/data channels exposed as WWAN ports, logging, or internal control endpoints.
- Important symbols: `enum port_ch` channel IDs, `struct port_ops`, `struct t7xx_port_conf`, `struct t7xx_port`, send/alloc helpers (`t7xx_port_send_skb`, `t7xx_port_send_ctl_skb`, `t7xx_ctrl_alloc_skb`).
- Dependencies/integration: Ports sit above CLDMA queues and below WWAN core. The channel namespace encodes peer direction and drives lookup in `t7xx_port_proxy.c`.
- Risks/study notes: TX and RX are intentionally asymmetric: TX is direct-to-queue, RX is queued per port. Sequence-number tracking (`seq_nums`) is per-port and used for warning/reporting, not hard enforcement.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_ctrl_msg.c`
- Purpose: Control-port receive thread and control-message parser for handshake, exception, and port-enumeration messages.
- Important symbols: `struct port_msg`, `control_msg_handler()`, `fsm_ee_message_handler()`, `t7xx_port_enum_msg_handler()`, `port_ctl_rx_thread()`, `ctl_port_ops`.
- Dependencies/integration: Feeds the FSM with HS2 and exception events, toggles ports through `t7xx_port_proxy_chl_enable_disable()`, and sends control replies back via `t7xx_port_send_ctl_skb()`.
- Risks: `CTL_ID_PORT_ENUM` handling sends an ACK/NACK but does not free the SKB in this path; ownership depends on lower layers and is worth verifying in surrounding code. The RX thread is single-consumer and bounded by `CTRL_QUEUE_MAXLEN`.
- Study notes: This is the textual protocol parser for the modem control plane. Port enumeration checks version plus head/tail patterns before enabling channels.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_proxy.c`
- Purpose: Port registry/router. Owns static port definitions, allocates the port proxy object, maps RX channels and queues to `t7xx_port` instances, resets per-port sequence numbers, and dispatches received CLDMA SKBs.
- Important symbols: `t7xx_port_conf[]` for normal mode, `t7xx_early_port_conf[]` for fastboot/dump mode, `t7xx_port_proxy_recv_skb()`, `t7xx_port_proxy_set_cfg()`, `t7xx_proxy_debug_ports_show()`.
- Dependencies/integration: Connects modem boot state/FSM to CLDMA queue layout and WWAN/debug/control port creation. Normal vs early config switches the active port universe during boot-stage transitions.
- Risks: Static config is the only source of channel-to-port mapping here; a wrong `rxq_index`/`path_id` pairing silently misroutes traffic. Debug ports are skipped during initial port init and only toggled later via sysfs.
- Study notes: The dispatch path is: CLDMA queue -> parse `ccci_header` -> find port by channel/path -> strip header -> invoke `port_conf->ops->recv_skb()`.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_proxy.h`
- Purpose: Port-proxy shared types, CCCI/control-message wire formats, and exported router APIs.
- Important symbols: `struct port_proxy`, `struct ccci_header`, `struct ctrl_msg_header`, control IDs (`CTL_ID_HS1_MSG`, `CTL_ID_PORT_ENUM`, etc.), port enum constants, queue limits.
- Dependencies/integration: Used by port router, control-message handling, modem handshake, and WWAN sub-port code.
- Risks/study notes: `PORT_ENUM_VER_MISMATCH` is an on-wire error code, not a local errno. `queue_ports` and `rx_ch_ports` precompute lookup buckets but are only as correct as `t7xx_port_conf`.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_trace.c`
- Purpose: Optional debugfs relay-based trace/log port for modem log traffic.
- Important symbols: relay callbacks, `t7xx_trace_port_recv_skb()` writing raw modem log bytes into relayfs, `t7xx_port_trace_md_state_notify()` lazily creating debugfs/relay objects when the modem reaches `MD_STATE_READY`.
- Dependencies/integration: Requires `CONFIG_WWAN_DEBUGFS`, WWAN core debugfs helpers (`wwan_get_debugfs_dir()`), and a port configured with `t7xx_trace_port_ops`.
- Risks/study notes: Uses a single `t7xx_dev->debugfs_dir` slot for trace output. Buffer-full behavior is drop-on-full with a ratelimited error.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_wwan.c`
- Purpose: WWAN-port backend for AT/MBIM/ADB/MIPC/Fastboot-style ports. Creates/removes WWAN core ports, enforces channel enable state, fragments fastboot writes, and forwards RX/TX between WWAN core and t7xx ports.
- Important symbols: `wwan_ops`, `t7xx_port_wwan_tx()`, `t7xx_port_fastboot_tx()`, `t7xx_port_ctrl_tx()`, `t7xx_port_wwan_recv_skb()`, `wwan_sub_port_ops`.
- Dependencies/integration: Uses WWAN core `wwan_create_port()/wwan_remove_port()/wwan_port_rx()`, FSM state checks, and the generic port send helpers from `t7xx_port_proxy.c`.
- Risks: `t7xx_port_ctrl_tx()` clones and transmits each frag-list skb independently; correctness depends on frag-list structure produced by WWAN core writes. RX drops packets when the port is unopened or channel-disabled, by design.
- Study notes: Fastboot bypasses CCCI framing via `t7xx_port_send_raw_skb()`, while other WWAN ports use normal CCCI-wrapped `t7xx_port_send_skb()`.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_reg.h`
- Purpose: Hardware register map and bit definitions for MHCCIF, PCIe MAC, DPMAIF, reset, PM, and interrupt blocks.
- Important symbols: H2D/D2H channel IDs, resume-state enums, interrupt enum `enum t7xx_int`, ATR offsets, DPMAIF register bases and masks, host event encodings.
- Dependencies/integration: This is the hardware ABI header consumed by nearly all low-level t7xx implementation files.
- Risks: There is a duplicate `#define MISC_RESET_TYPE_PLDR BIT(26)` in the same header. All offsets are bare constants; readers must keep track of which BAR/base each block is relative to.
- Study notes: For this subset, treat this as the register dictionary backing MHCCIF, PM suspend/resume, and DPMAIF descriptor/ring setup.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_state_monitor.c`
- Purpose: FSM/state-monitor implementation for modem boot, ready, exception, stopping, and reset transitions. Owns command/event queues, notifier fanout, the FSM thread, and stage-based boot sequencing.
- Important symbols: command/event queue helpers (`t7xx_fsm_append_cmd`, `t7xx_fsm_append_event`), `fsm_routine_start()`, `fsm_routine_exception()`, `fsm_routine_stopping()`, `fsm_main_thread()`, `wait_for_expected_dev_stage`.
- Dependencies/integration: Depends on modem ops, port proxy, PCI PM, MHCCIF, CLDMA, and register-level stage reporting. Notifiers feed netdev and port subsystems.
- Risks: Boot-stage handling can requeue `FSM_CMD_START` while polling device stage, so ordering is subtle. `t7xx_fsm_broadcast_ready_state()` notifies FSM listeners before port listeners, opposite of `t7xx_fsm_broadcast_state()`, which is a behavior detail to remember when tracing readiness bugs.
- Study notes: The sequence is PRE_START -> detect stage -> possibly early fastboot config or full Linux CLDMA bring-up -> wait for both `core_md.ready` and `core_ap.ready` -> finalize PM -> READY.

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_state_monitor.h`
- Purpose: FSM public enums, flags, and queue object definitions.
- Important symbols: FSM states/events/commands, `enum md_state`, `FSM_CMD_FLAG_*`, `struct t7xx_fsm_ctl`, `struct t7xx_fsm_event`, `struct t7xx_fsm_command`, `struct t7xx_fsm_notifier`.
- Dependencies/integration: Shared by modem ops, port control, netdev, and PCI code to post commands/events or observe modem state.
- Risks/study notes: `curr_state` and `md_state` are distinct; code uses both. `FSM_CMD_EX_REASON` is packed into `flag`, so command flags carry both control bits and an encoded exception reason.

## `sources/bpf-next/drivers/net/wwan/wwan_core.c`
- Purpose: Generic Linux WWAN framework core. Manages WWAN device objects, WWAN port character devices/GNSS devices, shared parent WWAN devices, rtnetlink WWAN link creation, default-link creation, TX/RX buffering, and port file operations.
- Important symbols: `struct wwan_device`, `struct wwan_port`, `wwan_create_port()/wwan_remove_port()`, `wwan_register_ops()/wwan_unregister_ops()`, port fops, `wwan_port_rx()`, `wwan_port_txon()/txoff()`, rtnl ops `wwan_rtnl_link_ops`.
- Dependencies/integration: Provides the infrastructure consumed by `t7xx_netdev.c`, `t7xx_port_wwan.c`, and the simulator `wwan_hwsim.c`. Also integrates optional GNSS and debugfs.
- Risks: Device/port lifetime is refcounted and globally serialized by `wwan_register_lock`; misuse can leak WWAN devices or race netdev teardown. Writes fragment user payload into SKB chains based on `frag_len`/`headroom_len`, so backend port implementations must accept that layout.
- Study notes: Distinguish two API layers: WWAN ops create/manage packet-data netdevs, WWAN ports expose character/GNSS endpoints.

## `sources/bpf-next/drivers/net/wwan/wwan_hwsim.c`
- Purpose: WWAN framework simulator for testing. Creates simulated WWAN devices with debugfs-driven create/destroy controls, dummy packet-data netdev support, AT command emulation, and optional NMEA/GNSS emulation.
- Important symbols: module param `devices`; `struct wwan_hwsim_dev` / `struct wwan_hwsim_port`; `wwan_hwsim_wwan_rtnl_ops`; AT parser `wwan_hwsim_at_emul_tx()`; NMEA timer path; debugfs create/destroy handlers and workqueue-based deletion.
- Dependencies/integration: Exercises WWAN core APIs (`wwan_register_ops`, `wwan_create_port`, `wwan_remove_port`) and optional GNSS integration. Uses its own device class plus top-level debugfs tree.
- Risks: Debugfs deletion is deferred to a workqueue specifically to avoid deadlocks with `debugfs_remove()`. Initial population loops can fail partway through and return early, leaving already-created simulated devices intact until module cleanup.
- Study notes: Useful as a reference backend for WWAN port semantics, especially AT echo/OK behavior and GNSS port handling.

## `sources/bpf-next/drivers/net/xen-netback/Makefile`
- Purpose: Build glue for the Xen netback backend module.
- Important symbols/configuration: `obj-$(CONFIG_XEN_NETDEV_BACKEND) := xen-netback.o`; composite object list `netback.o xenbus.o interface.o hash.o rx.o`.
- Dependencies/integration: `hash.c` is one of several objects linked into `xen-netback.o`; build is gated entirely by `CONFIG_XEN_NETDEV_BACKEND`.
- Risks/study notes: No conditional sub-objects here beyond the top-level Kconfig symbol, so feature slicing happens inside source via `#ifdef`, not in the Makefile.

## `sources/bpf-next/drivers/net/xen-netback/common.h`
- Purpose: Shared internal definitions for Xen netback: queue state, pending TX bookkeeping, RX metadata, hash configuration/cache, backend/device structures, and internal API declarations.
- Important symbols: `struct xenvif_queue`, `struct xenvif`, `struct pending_tx_info`, `MAX_PENDING_REQS`, `MAX_XEN_SKB_FRAGS`, hash structs (`xenvif_hash`, `xenvif_hash_cache_entry`), and many internal function prototypes.
- Dependencies/integration: Pulls Xen frontend/back-ring/grant-table headers and Linux net/core headers. `hash.c` operates directly on `struct xenvif_hash` defined here.
- Risks: The queue object is highly stateful, mixing IRQ/NAPI/kthread/RX/TX/grant-copy state. Many array sizes are ring-size derived and must match Xen ABI constants.
- Study notes: For subset-A, this header is mainly the context needed to read `hash.c`: hash state lives under `vif->hash`, including a small RCU-protected cache and double-buffered queue mapping tables.

## `sources/bpf-next/drivers/net/xen-netback/hash.c`
- Purpose: Xen netback packet-hash support. Computes and caches Toeplitz hashes for IPv4/IPv6 flows, exposes control-plane setters for hash algorithm/flags/key/mapping, and dumps state in debugfs.
- Important symbols: cache helpers `xenvif_add_hash()`, `xenvif_find_hash()`, `xenvif_flush_hash()`; datapath helper `xenvif_set_skb_hash()`; control handlers `xenvif_set_hash_alg()`, `xenvif_set_hash_key()`, `xenvif_set_hash_mapping_size()`, `xenvif_set_hash_mapping()`.
- Dependencies/integration: Uses Xen grant-copy operations to import guest-provided hash keys/mappings, flow dissector APIs for packet parsing, and RCU list handling for the cache. Consumers are other xen-netback files via declarations in `common.h`.
- Risks: `xenvif_find_hash()` updates `entry->seq` under RCU read lock without extra locking; that is intentional here but worth remembering when evaluating cache ordering guarantees. Hash mapping updates are staged through the inactive mapping bank then flipped with `mapping_sel`.
- Study notes: Hashing is disabled when `alg == NONE`. The fast path first rejects unsupported L3 types, then uses flow dissection to choose 2-tuple or 4-tuple material depending on enabled hash flags.
