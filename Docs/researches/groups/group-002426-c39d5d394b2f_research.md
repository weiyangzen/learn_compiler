## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_iq.h`
- Purpose: defines LiquidIO host-side input queue abstractions, instruction formats, soft-command buffers, queue stats, and the public IQ API. “Input” is from device perspective; in host terms these queues are transmit/egress.
- Important symbols: `REQTYPE_*` classifies completion/freeing behavior; `struct octeon_instr_queue` holds queue state, DMA ring pointers, indices, doorbell registers, locks, thresholds, and stats; `struct octeon_soft_command` is the control/response object with DMA-backed request/response/context storage and completion state.
- Format/config: supports both 32-byte and 64-byte instruction layouts via `struct octeon_instr_32B` and `union octeon_instr_64B`; queue field `iqcmd_64B` selects format; `allow_soft_cmds` restricts soft commands to queues such as queue 0.
- Dependencies/integration: consumed by request/response managers, NIC data/control send paths, and mailbox/control flows; depends on `struct octeon_device`, queue config unions, kernel DMA, spinlocks, atomics, and completions.
- Risks: many semantics are encoded by raw bitfields and request types, so mismatched `reqtype`, queue selection, or instruction variant can corrupt completion handling; soft command lifetime relies on `caller_is_done`, callback, and response-manager coordination.
- Study notes: track the full path `octeon_prepare_soft_command()` -> `octeon_send_soft_command()` -> IQ request list -> ordered response list; `INCR_INSTRQUEUE_PKT_COUNT` is the main stats mutation helper used across the subsystem.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mailbox.c`
- Purpose: implements PF/VF mailbox transport and mailbox command processing for LiquidIO devices.
- Important flow: `octeon_mbox_read()` reads one 64-bit mailbox word, advances mailbox state machine, ACKs reads, and flags protocol errors; `octeon_mbox_write()` waits for signal/ACK handshakes and serializes multiword messages; `octeon_mbox_process_message()` dispatches completed request/response handling.
- Commands handled: `OCTEON_VF_ACTIVE` returns driver version and PF/VF handshake word; `OCTEON_VF_FLR_REQUEST` triggers `pcie_flr()` on the owning VF device; `OCTEON_PF_CHANGED_VF_MACADDR` forwards MAC-change notification for VFs; `OCTEON_GET_VF_STATS` aggregates queue stats into `struct oct_vf_stats`.
- Dependencies/integration: uses `octeon_mbox` state from the header, queue stats from `octeon_iq.h` / `octeon_droq.h`, version constants from common headers, and PF/VF device helpers such as `octeon_pf_changed_vf_macaddr()`.
- Risks: mailbox protocol is stateful and uses polling waits with bounded retries; incorrect state transitions or missed ACK/SIG values push the mailbox into `OCTEON_MBOX_STATE_ERROR`. `schedule_timeout_uninterruptible()` loops make mailbox progress latency-sensitive.
- Study notes: the transport is half control-plane, half state machine; response callbacks are only invoked from `octeon_mbox_process_message()`, not directly from the read path.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mailbox.h`
- Purpose: defines LiquidIO mailbox protocol constants, message encoding, mailbox state, callback signature, and public mailbox APIs.
- Important symbols: `union octeon_mbox_message` packs `type`, `resp_needed`, `cmd`, `len`, and 6 parameter bytes into one `u64`; `struct octeon_mbox_cmd` carries payload words, queue number, receive status, and optional callback; `struct octeon_mbox` stores transport registers and current request/response state.
- Protocol/config: handshake constants are `OCTEON_PFVFSIG`, `OCTEON_PFVFACK`, `OCTEON_PFVFERR`; commands include VF activation, FLR request, MAC-address change, and VF stats fetch; mailbox payload capacity is `OCTEON_MBOX_DATA_MAX` 64-bit words.
- Dependencies/integration: requires `struct octeon_device`, Cavium workqueue types, MMIO mailbox registers, and the C file’s polling/state-machine logic.
- Risks: `union` bitfields assume consistent compiler/layout on supported kernel targets; `enum octeon_mbox_state` is used as a bitmask even though declared as an enum, so callers must preserve flag composition carefully.
- Study notes: read this header together with `octeon_mailbox.c`; the state names are the clearest guide to legal request/response transitions.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_main.h`
- Purpose: common LiquidIO driver header for shared helpers, buffer-free metadata, PCI BAR mapping, soft-command wait logic, and alignment macros.
- Important symbols: `struct octnet_buf_free_info` is the per-transmit completion context tying SKB/gather/DMA/soft-command together; `wait_for_sc_completion_timeout()` is the synchronous wait helper for firmware responses; `octeon_map_pci_barx()` / `octeon_unmap_pci_barx()` wrap BAR request/release + `ioremap`.
- Dependencies/integration: used broadly by request manager, NIC control path, and device setup; depends on PCI, MMIO, completions, and `struct octeon_device` internals such as `mmio[]`.
- Concurrency/lifetime: `wait_for_sc_completion_timeout()` sets `caller_is_done` on timeout/interruption to hand ownership back to response-management cleanup, avoiding double-free races between waiter and async completion path.
- Risks: BAR helpers use `baridx * 2` resource numbering, matching device layout assumptions; a mismatch with platform BAR numbering would mis-map resources. Soft-command wait logic depends on `sc_status` being updated by response-manager code before completion.
- Study notes: the comments above `wait_for_sc_completion_timeout()` are important design documentation for the done/zombie soft-command lists.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mem_ops.c`
- Purpose: implements host reads/writes into Octeon core/device memory via BAR1 mappings, including a fast path for a static console mapping and dynamic BAR1 remaps for general access.
- Important flow: `__octeon_pci_rw_core_mem()` is the core routine; it optionally uses `console_nb_info`’s pre-established mapping, otherwise locks `mem_access_lock`, saves current BAR1 index state, programs temporary mapping, copies data, then restores the index register.
- Endianness/config: on big-endian bitfield builds, `octeon_toggle_bar1_swapmode()` flips BAR1 swap mode around aligned 8-byte transfers; `octeon_pci_fastread()` / `fastwrite()` handle byte-prefix, 8-byte bulk, byte-tail copies.
- Dependencies/integration: uses `oct->fn_list.bar1_idx_*` hooks, MMIO BAR1 window `oct->mmio[1]`, console mapping metadata, and exported symbols for external driver consumers.
- Risks: the visible 4MB-boundary split calculation is subtle and safety-critical; any mistake here mis-addresses device memory. The dynamic remap path serializes with `mem_access_lock`, so high-frequency users will contend.
- Study notes: pair this with the BAR1 index/register definitions elsewhere in the driver; the exported 32/64-bit accessors wrap big-endian device values with `cpu_to_be*` / `be*_to_cpu`.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mem_ops.h`
- Purpose: public declarations for LiquidIO core-memory read/write helpers.
- Important API: `octeon_read_device_mem64()`, `octeon_read_device_mem32()`, `octeon_write_device_mem32()`, `octeon_pci_read_core_mem()`, and `octeon_pci_write_core_mem()`.
- Integration role: provides a narrow device-memory access surface over the more complex BAR1 remap logic implemented in `octeon_mem_ops.c`.
- Dependencies: callers need `struct octeon_device`; semantics assume BAR1-mapped core memory and the platform-specific function-pointer setup done elsewhere.
- Risks: no size/alignment validation is visible in the API layer; correct address range selection is entirely caller responsibility.
- Study notes: this header is thin; most of the real behavior is in the C file.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_network.h`
- Purpose: defines LiquidIO NIC-side per-interface state (`struct lio`), RX/TX buffer helpers, gather-list support, queue-control helpers, and network-facing utility APIs.
- Important symbols: `struct lio` is the central per-netdev state with queue mappings, gather lists, capabilities, PTP state, work items, and link information; `struct octnic_gather` models SG lists for TX; `recv_buffer_*` helpers manage page-backed RX buffers stored through `skb->cb`.
- Buffer model: RX uses page-backed buffers with half-page flip/recycle (`LIO_RXBUFFER_SZ`), DMA address caching in `struct octeon_skb_page_info`, and `lio_map_ring()` to produce device DMA pointers.
- Integration role: glue between Linux networking and lower-level IQ/DROQ/response code. Queue wake/stop helpers call into IQ stats macros and Linux subqueue APIs.
- Risks: the code overloads `skb->cb` with page metadata, so any competing user of `skb->cb` in adjacent paths would break assumptions. `recv_buffer_recycle()` hard-rejects buffers if NUMA node or refcount changed, which can increase RX allocation churn under memory pressure.
- Study notes: `wait_for_pending_requests()` and `wake_txqs()` show how higher-level shutdown and BQL/IQ completion feed back into networking state.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_nic.c`
- Purpose: implements higher-level NIC packet submission helpers on top of the IQ/soft-command infrastructure.
- Important flow: `octeon_alloc_soft_command_resp()` clones a prepared 64B command into a soft-command object, turns on response fields, fills `rptr`, and sets the timeout; `octnet_send_nic_data_pkt()` is a thin wrapper over `octeon_send_command()`; `octnet_send_nic_ctrl_pkt()` builds, sends, and optionally waits on a NIC control soft command.
- Control-path behavior: `octnic_alloc_ctrl_pkt_sc()` serializes `union octnet_cmd` plus optional user-defined data, endian-swaps the command block, initializes completion state, and prepares the soft command with `OPCODE_NIC/OPCODE_NIC_CMD`.
- Dependencies/integration: depends on IQ queue 0 soft-command semantics, `octeon_swap_8B_data()`, request-manager send path, and response-manager completion signaling.
- Risks: `octnet_send_nic_ctrl_pkt()` intentionally returns early for some commands while caller still holds higher-level locks; correctness depends on `caller_is_done` and done-list cleanup matching those fire-and-forget cases. Control commands are blocked when `cmd_resp_state == OCT_DRV_OFFLINE` except RX control.
- Study notes: this file is the bridge from NIC-specific command structs to the generic soft-command engine.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_nic.h`
- Purpose: declares NIC control/data packet wrapper structs and inline command builders for 64-byte PCI instructions.
- Important symbols: `struct octnic_ctrl_pkt` and `struct octnic_data_pkt` are the high-level submission containers; `union octnic_cmd_setup` encodes gather/checksum/timestamp flags and payload sizing; `octnet_prepare_pci_cmd_o2()` and `_o3()` fill chip-specific instruction headers.
- Format/config: CN6xxx uses `ih2`/O2 format, later CN23xx uses `ih3` + `pki_ih3`/O3 format. Both encode `OPCODE_NIC` and `OPCODE_NIC_NW_DATA`, ordered tags, per-port QoS, gather count or data size, and checksum/timestamp flags in IRH OSSP.
- Dependencies/integration: consumes queue metadata from `oct->instr_queue[setup->s.iq_no]->txpciq`; called by higher-level TX path before `octnet_send_nic_data_pkt()`.
- Risks: these builders reach into queue configuration at send time, so invalid `iq_no` or stale queue state will build malformed hardware commands. The inline full-queue check reserves two entries, matching IQ posting logic.
- Study notes: compare O2 vs O3 builders to understand device-generation differences in PKI header handling and queue/port tagging.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/request_manager.c`
- Purpose: owns instruction-queue allocation, posting, doorbell management, request-list bookkeeping, and initial completion handoff for LiquidIO transmit/control traffic.
- Important flow: `octeon_setup_iq()` allocates an IQ object and calls `octeon_init_instr_queue()`; posting goes through `octeon_send_command()` -> `__post_command2()` -> request-list entry; completion harvesting goes through `octeon_flush_iq()` -> `lio_process_iq_request_list()`.
- Queue/config details: per-IQ DMA descriptor rings and `request_list[]` arrays are sized from chip config; queue 0 gets `allow_soft_cmds` and `post_lock`; a per-IQ delayed workqueue runs `check_db_timeout()` to flush doorbells and fetch completions if interrupts do not.
- Dependencies/integration: uses chip-specific config macros, device function pointers like `setup_iq_regs()` / `update_iq_read_idx()`, BQL helpers from `octeon_main.h`, response lists from `response_manager.h`, and reqtype-specific free functions registered via `octeon_register_reqtype_free_fn()`.
- Risks: `reqtype_free_fn` is a global two-dimensional table keyed by `octeon_id` and request type; mis-registration or missing entries can leak or crash on completion. Completion handling for `REQTYPE_RESP_NET` and `REQTYPE_SOFT_COMMAND` assumes `buf` is an `octeon_soft_command *` and appends it to the ordered response list.
- Study notes: the split between “instruction fetched from IQ” and “firmware response DMA completed” is central. IQ flush only moves objects into the ordered response list; actual request completion finishes in `response_manager.c`.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/response_manager.c`
- Purpose: manages ordered soft-command response completion, timeout detection, callback/completion signaling, and periodic polling of pending response DMA.
- Important flow: `octeon_setup_response_list()` initializes response lists and creates the `dma-comp` workqueue; `lio_process_ordered_list()` inspects the head of `OCTEON_ORDERED_SC_LIST`, checks whether the firmware-updated status word changed from `COMPLETION_WORD_INIT`, translates firmware status, handles timeout, and then moves the soft command to done/zombie state or invokes its callback.
- Completion model: non-callback soft commands go to `OCTEON_DONE_SC_LIST`; if the caller is still waiting, `complete(&sc->complete)` wakes it. Callback-based commands are callback-owned after dispatch; timed-out callback commands are placed on the zombie list.
- Dependencies/integration: receives soft commands from `lio_process_iq_request_list()` in request-manager; uses `octeon_free_sc_done_list()` from request-manager support code to recycle completed commands.
- Risks: this is head-of-line ordered processing; one stuck oldest soft command can block later ordered entries until timeout. Status-word validation uses a bytewise non-`0xff` heuristic plus endian swap, so firmware must write completion status atomically in the expected format.
- Study notes: `oct_poll_req_completion()` only reschedules itself while ordered pending count is nonzero; that workqueue is the forward-progress engine for synchronous soft-command users.

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/response_manager.h`
- Purpose: defines response-list structures, request status/error codes, list identifiers, and the response-manager API.
- Important symbols: `struct octeon_response_list` is a list head + spinlock + pending count; `OCTEON_ORDERED_SC_LIST`, `OCTEON_DONE_SC_LIST`, and `OCTEON_ZOMBIE_SC_LIST` are the soft-command paths actually used by the visible code; `MAX_ORD_REQS_TO_PROCESS` caps per-pass ordered completion work.
- Status model: separates driver-side request states (`OCTEON_REQUEST_PENDING`, `_TIMEOUT`, etc.) from firmware-originated status codes via `FIRMWARE_STATUS_CODE(status)`.
- Dependencies/integration: used by request-manager and NIC control paths to track async request lifecycle and by waiters to interpret completion status.
- Risks: the enum namespace mixes generic request states and special sentinel values like `OCTEON_REQUEST_NO_IQ_SPACE = 0x7FFFFFFF`; callers must not treat statuses as small dense enums.
- Study notes: the comments here explain why ordered processing exists and why per-invocation work is bounded.

## `sources/bpf-next/drivers/net/ethernet/cavium/octeon/Makefile`
- Purpose: build rule for the older Octeon management-port Ethernet driver subtree.
- Important configuration: only `octeon_mgmt.o` is built, gated by `CONFIG_OCTEON_MGMT_ETHERNET`.
- Integration role: this subtree is separate from LiquidIO/Thunder; it targets Octeon SoC management/MII ports via platform-device registration rather than PCI SR-IOV queues.
- Risks: none in logic; the key study point is that this Makefile exposes a distinct driver family with independent build toggling.
- Study notes: the minimal Makefile makes the subtree boundary explicit.

## `sources/bpf-next/drivers/net/ethernet/cavium/octeon/octeon_mgmt.c`
- Purpose: full platform driver for Octeon management/MII ports, covering ring setup, RX/TX, NAPI, PHY/link handling, IRQs, MAC filtering, and hardware timestamping.
- Important structure: `struct octeon_mgmt` stores register bases, port identity, TX/RX rings and indices, IRQ/tasklet/NAPI state, link cache, and OF/PHY resources. `union mgmt_port_ring_entry` is the hardware ring descriptor format.
- RX/TX path: RX ring is prefilled with DMA-mapped SKBs in `octeon_mgmt_rx_fill_ring()`, packets are harvested in NAPI via `octeon_mgmt_receive_packets()` / `octeon_mgmt_receive_one()`, and TX uses a ring + `tx_list` queue with a tasklet-based cleanup path that also handles TX hardware timestamps.
- Hardware/config: many register offsets for MIX and AGL/GMX blocks are defined locally; open path programs ring bases, thresholds, GMX framing rules, PHY mode, interrupt enables, and CN6xxx-specific timing/clock controls. `octeon_mgmt_hwtstamp_set()` enables PTP timestamp support only on CN6xxx.
- Dependencies/integration: platform driver with OF resources (`cell-index`, `phy-handle`), Cavium CSR accessors (`cvmx_read_csr`/`write_csr`), PHY framework, NAPI, ethtool ops, and timestamping APIs.
- Risks: split-RX-packet reassembly in `octeon_mgmt_receive_one()` is a fallback for MTU transitions and allocates/copies under NAPI; failure paths drop the entire chained packet. The code mixes direct `netdev->stats` updates from multiple contexts but often uses `p->lock` around error/collision updates only.
- Study notes: this driver is much more monolithic than LiquidIO/Thunder. Read `open`/`stop` first, then IRQ/NAPI, then link/filtering code.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/Makefile`
- Purpose: build rules for Cavium Thunder NIC drivers.
- Important configuration: `thunder_xcv.o`, `thunder_bgx.o`, `nicpf.o`, and `nicvf.o` are independently gated by `CONFIG_THUNDER_NIC_*`; `nicpf` is built from `nic_main.o`; `nicvf` is built from `nicvf_main.o`, `nicvf_queues.o`, and `nicvf_ethtool.o`.
- Integration role: shows the PF/VF split explicitly and that the visible files here are only part of the Thunder driver stack.
- Risks: no runtime logic here; the main study implication is that many referenced helpers live in files not included in this work item.
- Study notes: use this to separate PF control-plane code (`nic_main.c`) from VF dataplane/ethtool code.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nic.h`
- Purpose: central Thunder NIC shared header for PF/VF constants, interrupt layout, RSS/PFC/stats structs, VF mailbox ABI, and `struct nicvf`.
- Important symbols: `struct nicvf` is the VF runtime state with queue sets, XDP/PTP/RSS/PFC/link/interrupt/statistics fields; mailbox ABI is defined by `union nic_mbx` plus message structs like `nic_cfg_msg`, `qs_cfg_msg`, `rss_cfg_msg`, `bgx_link_status`, `pfc`, and `xcast`.
- Configuration/ABI: hardcodes PCI device/subsystem IDs, VF counts, interrupt vector layouts, queue limits, RSS key/table sizing, mailbox opcodes, and many stats enums. `NIC_PF_VF_MAILBOX_SIZE` is 2 64-bit words, so the PF/VF mailbox ABI is strictly 128 bits.
- Dependencies/integration: shared by PF (`nic_main.c`) and VF files; depends on `thunder_bgx.h`, queue definitions from unseen headers, Linux network/PCI/interrupt APIs, and optional PTP support.
- Risks: the mailbox ABI relies on packed C struct layout inside `union nic_mbx`; compatibility depends on both PF and VF using the same layout and endianness assumptions. `struct nicvf` is large and stateful, with many asynchronous paths (tasklets, delayed work, workqueues, mailbox flags) visible even in the declaration.
- Study notes: for PF/VF coordination, the mailbox message definitions in this header are the key contract.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nic_main.c`
- Purpose: Thunder NIC PF driver implementing hardware init, SR-IOV bring-up, VF mailbox service, scheduling/channel configuration, and mailbox interrupt handling.
- Important flow: `nic_probe()` enables PCI, maps PF BAR, derives node ID, loads hardware capabilities, initializes hardware, builds VF-to-LMAC mapping, registers mailbox MSI-X, and enables SR-IOV. Runtime VF control is largely handled through `nic_handle_mbx_intr()` dispatch.
- Hardware/config: `struct hw_info` captures per-chip resource geometry; `nic_get_hw_info()` branches by subsystem ID; `nic_init_hw()` programs core PF config, backpressure, PKIND defaults, timer config, VLAN stripping, and minimum drop level. `nic_set_lmac_vf_mapping()` assigns VFs to BGX/LMAC interfaces and credits.
- Mailbox/control plane: PF responds to VF READY/ACK/NACK, queue config, CPI/RSS config, MAC/MTU changes, loopback, pause frame config, timestamp enable, multicast/xcast mode, stats reset, and link-status requests. `nic_send_msg_to_vf()` handles pass1 vs later mailbox write ordering.
- Dependencies/integration: uses register offsets from `nic_reg.h`, BGX helpers from `thunder_bgx.h`, Linux PCI/SR-IOV/MSI-X, and the mailbox ABI from `nic.h`. It is control-plane only; actual VF dataplane lives in other files.
- Risks: mailbox handler is large and mixes validation, register programming, and VF bookkeeping; a bad message or partial state can affect per-VF hardware state. Several routines assume visible VF-to-LMAC mappings and chip capabilities remain consistent after probe. `nic_rcv_queue_sw_sync()` busy-waits on a hardware-done bit with a finite decrement loop.
- Study notes: start from `nic_handle_mbx_intr()` to understand PF responsibilities; then inspect `nic_config_cpi()`, `nic_config_rss()`, and `nic_tx_channel_cfg()` for the queueing/scheduler model.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nic_reg.h`
- Purpose: register map and low-level bitfield layout definitions for Thunder NIC PF/VF hardware.
- Important content: PF and VF CSR offsets, mailbox offsets, queue register blocks, interrupt-vector register bases, parser/tunnel constants, and `struct pkind_cfg` bitfield layout.
- ABI/config role: this file is the hardware/software contract for register programming used by both PF and VF code. Constants like `NIC_Q_NUM_SHIFT`, `NIC_QS_ID_SHIFT`, and `NIC_VF_NUM_SHIFT` are central to address composition.
- Dependencies/integration: used extensively by `nic_main.c` and VF-side queue/ethtool code; tunnel-related constants drive VXLAN/Geneve parsing enablement in PF code.
- Risks: register map errors are catastrophic; many offsets are sparse/high absolute values. `struct pkind_cfg` depends on endianness macros and exact bitfield packing.
- Study notes: treat this as reference material while reading PF/VF code rather than a standalone logic file.

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/nicvf_ethtool.c`
- Purpose: Thunder VF ethtool implementation covering link reporting, stats, register dumps, coalescing/ring parameters, RSS configuration, queue/channel count changes, pause parameters, and timestamp capability reporting.
- Important flow: stats are assembled from hardware counters, per-CPU driver stats, queue stats, and BGX stats; RSS handlers expose and mutate the VF’s local RSS key/indir table and program hardware via `nicvf_set_rss_key()` / `nicvf_config_rss()`.
- Interface/config: ring sizes are validated and rounded to powers of two; channel changes may alter XDP feature flags and secondary queue-set count; `get_regs()` dumps a fixed `NIC_VF_REG_COUNT` worth of VF registers and queue CSRs.
- Dependencies/integration: uses `struct nicvf`, VF register accessors from unseen queue/VF files, mailbox-backed pause control, BGX/PTP support, and Linux ethtool netlink-era callbacks.
- Risks: `nicvf_get_regs()` appears to have a likely bug in the RX stats dump loop, using `stat` in the register offset while incrementing `i`; that would read incorrect offsets if unchanged elsewhere. Many setters restart the interface when running, so correctness depends on unseen `nicvf_stop()` / `nicvf_open()` teardown/reinit behavior.
- Study notes: this file is a good summary of what the VF exposes operationally: queue geometry, RSS, pause, timestamping, and extensive stats.
