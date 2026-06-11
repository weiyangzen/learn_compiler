## `sources/bpf-next/drivers/s390/net/ctcm_fsms.c`
- Purpose: implements the runtime state machines for the `ctcm` s390 channel-to-channel network driver: per-channel FSMs for classic CTC and MPC mode, plus the interface/device FSM coordinating RX/TX channel lifecycles.
- Important symbols: `dev_state_names[]`, `dev_event_names[]`, `ctc_ch_event_names[]`, `ctc_ch_state_names[]` provide human-readable FSM tables; `ch_fsm[]` and `ctcmpc_ch_fsm[]` encode channel state/event/action dispatch; `dev_fsm[]` does the same for the netdevice state; exported lengths (`ch_fsm_len`, `mpc_ch_fsm_len`, `dev_fsm_len`) feed generic FSM initialization.
- Core classic-CTC actions: `ctcm_ccw_check_rc()` converts `ccw_device_*` return codes into FSM events; `chx_txdone()` finalizes TX, updates stats, drains queues, and may chain more data from `collect_queue`; `chx_rx()` validates received block framing and calls `ctcm_unpack_skb()`; `chx_firstio()/chx_rxidle()/ctcm_chx_txidle()` perform startup handshakes; `ctcm_chx_setmode()/start()/haltio()/restart()` drive CCW programs and timers.
- Core MPC-specific actions: `ctcmpc_chx_txdone()` builds TH/PDU-framed aggregates and handles sweep suppression; `ctcmpc_chx_rx()` routes received data into tasklets depending on MPC group state; `ctcmpc_chx_attn()/attnbusy()/resend()` synchronize XID negotiation with group FSM state; `ctcmpc_chx_send_sweep()` emits sweep request/response packets over the write channel.
- Dependencies: tightly coupled to `fsm.h` generic FSM engine, `ctcm_main.h` channel/device structures and helpers, `ctcm_mpc.h` TH/PDU/XID formats and group actions, plus s390 CCW I/O (`ccw_device_start`, `ccw_device_halt`, `get_ccwdev_lock`, normalized CDA helpers).
- Integration role: this is the control plane for the driver. IRQ handling in `ctcm_main.c` turns device status into `CTC_EVENT_*`; transmit/receive paths rely on these FSM transitions to know when buffers are valid, when I/O may start, and when recovery or restart is required.
- Risks: heavy timer/state coupling means missed `fsm_deltimer()` or unexpected event ordering can cause duplicate I/O or restart loops; several actions do conditional lock acquisition based on event/IRQ context, noted in comments as awkward for static analysis; queue cleanup manually adjusts skb refcounts before freeing, so ownership bugs would be subtle; MPC handshake logic spans both channel and group FSMs and is particularly fragile to race conditions.
- Study notes: follow three layers together for comprehension: IRQ/status to `CTC_EVENT_*`, channel FSM transitions, then device/group FSM notifications (`DEV_EVENT_*`, `MPCG_EVENT_*`). The two FSM tables are the fastest map of supported recovery behavior.

## `sources/bpf-next/drivers/s390/net/ctcm_fsms.h`
- Purpose: declares the FSM-facing ABI for the CTC/MPC driver: channel events/states, device events/states, MPC group states/events, exported FSM tables, and cross-file action prototypes.
- Important symbols: `enum ctc_ch_events` defines I/O result, unit-check, machine-check, timer, command, and MPC-only events; `enum ctc_ch_states` defines base channel states plus MPC-expanded XID states; `enum dev_states` and `enum dev_events` describe netdevice lifecycle; `enum mpcg_events` and `enum mpcg_states` define the MPC group-level negotiation state machine.
- Configuration/ABI notes: the `*_NR_*` markers are used as FSM dimensions and must remain the last element of their respective ranges; MPC extends the base CTC enums by assigning `CTC_EVENT_SEND_XID = CTC_NR_EVENTS` and `CH_XID0_PENDING = CTC_NR_STATES`, so ordering is part of the contract.
- Dependencies: includes `fsm.h` and `ctcm_main.h`; all arrays named here (`ctc_ch_event_names`, `ctc_ch_state_names`, `dev_state_names`, `dev_event_names`, `ch_fsm`, `ctcmpc_ch_fsm`, `dev_fsm`) are defined in `ctcm_fsms.c`.
- Integration role: central shared vocabulary across `ctcm_main.c`, `ctcm_fsms.c`, and `ctcm_mpc.c`; generic FSM instances are sized and named from these enums and string tables.
- Risks: enum ordering changes would silently corrupt jump-table indexing and string lookups; comments document protocol semantics but code elsewhere assumes exact numeric ranges.
- Study notes: read this file first when navigating the driver; it gives the state-space without requiring the full action implementations.

## `sources/bpf-next/drivers/s390/net/ctcm_main.c`
- Purpose: main driver implementation for classic CTC and MPC variants: device setup/teardown, channel allocation, interrupt dispatch, skb transmit/receive framing, netdevice ops, and module registration.
- Important symbols: `ctcm_unpack_skb()` parses classic CTC block format and emits packets with `netif_rx()`; `ctcm_ch_alloc_buffer()` and `ctcm_checkalloc_buffer()` manage DMA-capable transfer skbs bound to CCW slots; `ctcm_transmit_skb()` and `ctcmpc_transmit_skb()` build classic and MPC wire formats and start CCW programs; `ctcm_irq_handler()` converts IRB status into FSM events; `add_channel()` constructs per-channel CCW programs and FSM instances; `ctcm_new_device()` binds channels into a netdevice; `ctcm_init()/ctcm_exit()` register the ccw/ccwgroup drivers.
- Important configuration: classic CTC uses `LL_HEADER_LENGTH + 2` framing; MPC uses `TH_HEADER_LENGTH + PDU_HEADER_LENGTH`; MTU validation in `ctcm_change_mtu()` depends on protocol and current buffer size; MPC path uses `MPC_BUFSIZE_DEFAULT`, classic path uses `CTCM_BUFSIZE_DEFAULT`.
- Dependencies: consumes FSM definitions from `ctcm_fsms.h`, structures/helpers from `ctcm_main.h`, and MPC group support from `ctcm_mpc.c`; deeply tied to s390 CCW infrastructure, normalized CDA/IDAL handling, `net_device` API, tasklets, and ccwgroup lifecycle.
- Integration role: this is the driver hub. Sysfs mutates `ctcm_priv`; IRQs feed channel FSMs; FSM actions call back into helpers declared here; netdev ops expose the driver to the networking stack; ccwgroup setup wires s390 devices into netdevices.
- Risks: buffer ownership is intricate, especially around fallback copies when IDAL setup fails or skb memory crosses 2G; `channel_get()`/`channel_remove()` rely on a global linked list and in-use flags rather than a more local ownership model; teardown/error paths interleave netdevice unregister, FSM free, offline transitions, and channel list cleanup, so ordering bugs would be costly.
- Study notes: the most useful path to trace is `ctcm_tx()` or `ctcmpc_tx()` -> `*_transmit_skb()` -> completion event in `ctcm_fsms.c`, then separately `ctcm_irq_handler()` -> `fsm_event()` -> RX or recovery action.

## `sources/bpf-next/drivers/s390/net/ctcm_main.h`
- Purpose: common internal header for the CTC/MPC driver: protocol constants, channel/device data structures, busy-queue helpers, buffer helpers, and shared macros.
- Important symbols: `struct channel` is the core per-path runtime object with CCWs, IRB copy, transfer skb, queues, timers, tasklets, MPC negotiation state, and profiling counters; `struct ctcm_priv` is per-netdevice private data carrying stats, device FSM, protocol, restart timer, and RX/TX channel pointers; `struct ll_header` defines the classic CTC link-layer header.
- Configuration constants: protocol IDs `CTCM_PROTO_*`, CCW command codes, default/limit buffer sizes, timer values, read/write direction constants, and channel flag bits such as `CHANNEL_FLAGS_BUFSIZE_CHANGED`.
- Inline helpers: `ctcm_clear_busy_do()`, `ctcm_clear_busy()`, `ctcm_test_and_set_busy()` bridge driver-local busy state to the netdev queue; `ctcm_less_than()` sorts channel IDs numerically; `ctcm_checkalloc_buffer()` lazily reallocates transfer buffers when needed.
- Dependencies: includes `fsm.h`, `ctcm_dbug.h`, and `ctcm_mpc.h`; many macros assume global debug flags and MPC definitions exist.
- Integration role: shared layout contract across all `ctcm_*` source files; CCW/FSM actions mutate these structs directly, so field semantics here effectively define the driver's internal ABI.
- Risks: many fields are multiplexed across classic and MPC modes inside one struct, increasing accidental misuse risk; busy handling depends on a single bit in `tbusy` plus external queue stop/wake behavior; `ctcm_checkalloc_buffer()` frees and reallocates buffers implicitly when `CHANNEL_FLAGS_BUFSIZE_CHANGED` is set.
- Study notes: understanding `struct channel` is essential; nearly every action in the FSM and IRQ path operates by mutating a small subset of its fields.

## `sources/bpf-next/drivers/s390/net/ctcm_mpc.c`
- Purpose: implements the MPC/SNA-specific extension layer: exported control API for consumers, MPC group FSM, XID negotiation, PDU/TH receive processing, sweep handling, and discontact/error recovery.
- Important symbols: exported entry points `ctc_mpc_alloc_channel()`, `ctc_mpc_establish_connectivity()`, `ctc_mpc_dealloc_ch()`, and `ctc_mpc_flow_control()` expose a higher-level control API; `ctcmpc_unpack_skb()` parses MPC TH/PDU framing and control packets; `ctcmpc_bh()` is the receive tasklet; `ctcmpc_init_mpc_group()` builds `struct mpc_group`; `mpcg_fsm[]` plus actions such as `mpc_action_go_ready()`, `mpc_action_go_inop()`, `mpc_action_doxid0()`, `mpc_action_doxid7()`, `mpc_action_rcvd_xid0()`, and `mpc_action_rcvd_xid7()` drive XID handshakes.
- Protocol definitions in use: static `init_xid`, `thnorm`, and `thdummy` are the base negotiation templates; `mpc_validate_xid()` compares direction, flags, IDs, and buffer lengths, and selects XSIDE/YSIDE based on adjacent/sender ID ordering.
- Dependencies: uses `ctcm_main.h`, `ctcm_mpc.h`, and `ctcm_fsms.h`; assumes channel/device FSMs from `ctcm_fsms.c` will call group helpers at precise points; receives packets via channel tasklets scheduled in `ctcm_fsms.c` and transmit setup from `ctcm_main.c`.
- Integration role: adds a second control plane on top of the basic CTC driver. Device/channel FSMs bring paths up; this file then negotiates group readiness and frames/deframes the higher-level MPC transport.
- Risks: MPC state is split between per-channel FSM state, per-device FSM state, and group FSM state, making race analysis difficult; many callbacks and recovery paths null or reuse function pointers and shared skb templates; flow-control and out-of-sequence handling can escalate to `MPCG_EVENT_INOP`, so transient ordering problems can cause full group resets.
- Study notes: trace the negotiation in layers: `mpc_channel_action()` activates `CH_XID0_PENDING`, channel ATTN/FINSTAT events in `ctcm_fsms.c` feed `MPCG_EVENT_XID*`, then `mpc_group_ready()` transitions the group to data mode and primes RX/TX idle states.

## `sources/bpf-next/drivers/s390/net/ctcm_mpc.h`
- Purpose: declares the MPC protocol ABI and runtime structures shared across the driver and external consumers.
- Important symbols: exported MPC control API declarations; packed wire-format structs `xid2`, `th_header`, `th_addon`, `th_sweep`, `pdu`, and `qllc`; `struct mpcg_info` packages control-packet context for FSM delivery; `struct mpc_group` stores group-wide negotiation, channel counts, outstanding XID counters, sweep state, callbacks, and its own FSM/timer.
- Configuration/protocol constants: `ETH_P_SNA_DIX`, XID options and side IDs, TH flag values such as `TH_HAS_PDU`, `TH_SWEEP_REQ`, `TH_DISCONTACT`, PDU flags such as `PDU_LAST`/`PDU_CNTL`, QLLC command values, and MPC-specific control constants like `MPC_XID_TIMEOUT_VALUE`, `MPC_CHANNEL_ADD`, `XSIDE`, `YSIDE`.
- Dependencies: includes `fsm.h`; relies on `struct channel` from `ctcm_main.h` through forward use inside structs and function signatures.
- Integration role: this is the wire-format and control-structure contract that makes the MPC layer possible; both `ctcm_main.c` and `ctcm_fsms.c` use these definitions to build or parse TH/PDU/XID data.
- Risks: packed layout and constant field sizes make this ABI-sensitive; any change to field order, size, or alignment would alter on-wire behavior; several callbacks use raw function pointers with fixed signatures and no wrapper types.
- Study notes: compare this header directly against `ctcmpc_transmit_skb()` and `ctcmpc_unpack_skb()` to see exactly how the protocol headers are constructed and consumed.

## `sources/bpf-next/drivers/s390/net/ctcm_sysfs.c`
- Purpose: provides sysfs attributes for runtime inspection and limited configuration of CTCM devices.
- Important symbols: `ctcm_buffer_show()/ctcm_buffer_write()` expose `buffer`; `ctcm_proto_show()/ctcm_proto_store()` expose `protocol`; `ctcm_type_show()` reports detected channel type; `stats_show()/stats_write()` print or reset profiling counters; `ctcm_attr_groups[]` is the exported attribute group used by the device type in `ctcm_main.c`.
- Configuration behavior: buffer writes validate against `CTCM_BUFSIZE_LIMIT` and minimum MTU framing requirements, propagate the new size into both channels, and mark both with `CHANNEL_FLAGS_BUFSIZE_CHANGED`; protocol writes accept only a subset of `CTCM_PROTO_*` values and simply store into `priv->protocol`.
- Dependencies: uses `ctcm_main.h` structures and helper macros; assumes `priv->channel[CTCM_READ/WRITE]` and the netdevice are already present for buffer/stat access.
- Integration role: this is the operator-facing management surface for the driver, attached via `ctcm_devtype.groups` and the global `ctcm_attr_groups`.
- Risks: `protocol` can be changed by sysfs but this file shows no coordination with already-initialized channels/FSMs, so changing it on a live device may be unsafe unless other code constrains usage; stats output goes to kernel log via `printk` rather than returning detailed text through sysfs, which is unusual; `priv->channel[WRITE]` uses bare `WRITE`, relying on an external macro definition.
- Study notes: buffer resizing is lazy; actual transfer buffers are reallocated later when `ctcm_checkalloc_buffer()` notices `CHANNEL_FLAGS_BUFSIZE_CHANGED`.

## `sources/bpf-next/drivers/s390/net/fsm.c`
- Purpose: generic finite-state-machine helper library reused by the CTCM driver.
- Important symbols: `init_fsm()` allocates an `fsm_instance`, its metadata, and a state/event jump matrix from a template of `fsm_node` entries; `kfree_fsm()` frees the instance and internals; `fsm_settimer()`, `fsm_addtimer()`, `fsm_deltimer()`, and `fsm_modtimer()` wrap kernel timers and emit FSM events on expiry; `fsm_getstate_str()` returns current state names.
- Dependencies: paired with inline dispatch helpers in `fsm.h`; uses kernel timers, atomics, and slab allocation; exported with `EXPORT_SYMBOL`.
- Integration role: every CTCM device, channel, and MPC group FSM instance is constructed through this file; timer expiry feeds directly into the same event-dispatch mechanism used by interrupts and callers.
- Risks: jump-table indexing depends entirely on correct enum ranges and template values from callers; timer helpers reinitialize timer structs on each add/modify, so misuse by callers could replace pending state unexpectedly.
- Study notes: this is deliberately small. Most behavior lives in callers’ `fsm_node` tables and action functions, not here.

## `sources/bpf-next/drivers/s390/net/fsm.h`
- Purpose: public header for the generic FSM helper, defining structures, inline dispatch/state helpers, and timer APIs.
- Important symbols: `fsm_function_t`, `fsm`, `fsm_instance`, `fsm_node`, and `fsm_timer`; inline `fsm_event()` dispatches based on current state and event index into the jump matrix; `fsm_newstate()` atomically updates state and wakes waiters; `fsm_getstate()` is a simple atomic read.
- Configuration/debugging: `FSM_DEBUG`, `FSM_TIMER_DEBUG`, and `FSM_DEBUG_HISTORY` compile in printk tracing and bounded history recording; `FSM_HISTORY_SIZE` controls the ring buffer size when enabled.
- Dependencies: kernel atomics, timers, wait queues, strings, and slab APIs.
- Integration role: defines the minimal ABI consumed by `ctcm_fsms.c`, `ctcm_main.c`, and `ctcm_mpc.c`; all higher-level FSM behavior relies on these inline semantics.
- Risks: `fsm_event()` returns nonzero both for invalid input and for “no action defined”, so callers that do not distinguish those cases may lose diagnostics; state/event numbers are trusted once range checks pass.
- Study notes: the inline `fsm_event()` indexing formula `nr_states * event + state` explains why the enum ordering in the CTCM headers is critical.

## `sources/bpf-next/drivers/s390/net/ism.h`
- Purpose: hardware/protocol header for the s390 ISM PCI driver, defining command formats, event queue layout, device runtime state, and low-level I/O helpers.
- Important symbols: command IDs such as `ISM_REG_SBA`, `ISM_REG_IEQ`, `ISM_REG_DMB`, `ISM_SIGNAL_IEQ`; request/response unions `ism_reg_sba`, `ism_reg_ieq`, `ism_read_gid`, `ism_qi`, `ism_query_rgid`, `ism_reg_dmb`, `ism_sig_ieq`, `ism_unreg_dmb`; runtime structs `ism_eq`, `ism_sba`, and `ism_dev`.
- ABI/binary-tooling notes: most command unions are explicitly `__aligned(...)`; event queue and summary-bit-array layouts are hardware-facing and fixed-size; `ISM_CREATE_REQ` and low-level helpers `__ism_read_cmd()`, `__ism_write_cmd()`, and `__ism_move()` build zPCI requests directly.
- Dependencies: s390 PCI/zPCI headers, DIBS APIs, DMA concepts, and kernel bitmaps/spinlocks.
- Integration role: provides the hardware contract consumed by `ism_drv.c`; nothing here is CTCM-specific.
- Risks: layout changes would break device command ABI; the DMB bitmap intentionally skips the first word for alignment, so callers must respect `ISM_DMB_WORD_OFFSET`/`ISM_DMB_BIT_OFFSET`; low-level helpers advance raw pointers and lengths in 8-byte units.
- Study notes: this file is the right place to understand what the driver sends to firmware/device before reading the operational code in `ism_drv.c`.

## `sources/bpf-next/drivers/s390/net/ism_drv.c`
- Purpose: implements the s390 ISM PCI driver, integrating hardware commands from `ism.h` with the DIBS subsystem and Linux PCI/IRQ infrastructure.
- Important symbols: `ism_cmd()` serializes device commands with `cmd_lock`; `register_sba()/register_ieq()` and matching unregister helpers allocate/register the summary bit array and event queue; `ism_register_dmb()/ism_unregister_dmb()` allocate DMA buffers, register them with hardware, and map them to DIBS clients; `ism_signal_ieq()` sends remote events; `ism_move()` performs DMB data transfer in page-bounded chunks; `ism_handle_irq()` processes buffer bits and event queue entries; `ism_probe()/ism_remove()` manage lifecycle.
- Dependencies: uses `ism.h` command ABI, DIBS core APIs (`dibs_dev_alloc`, `dibs_dev_add`, client callbacks), PCI DMA/IRQ APIs, s390 zPCI accessors, and debug infrastructure.
- Integration role: this is an adapter driver from ISM hardware into the generic DIBS abstraction. Clients see a `dibs_dev` with operations from `ism_ops`, while the driver hides the command protocol, DMA buffer registration, and IRQ decoding.
- Risks: command transport assumes request/response buffers are reused in place and reads only the fixed header before conditionally fetching the full response; DMB allocation/free uses bitmap bookkeeping plus DMA mappings and must stay synchronized with DIBS client arrays; IRQ handler holds `dibs->lock` while dispatching client callbacks, so callback behavior must be compatible with that context.
- Study notes: the most informative call chain is `ism_probe()` -> `ism_dev_init()` -> `register_sba()/register_ieq()`, then `ism_handle_irq()` for steady-state behavior; `ism_ops` summarizes the driver’s externally visible surface.
