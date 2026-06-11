## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tc_lib.c`
- Purpose: TC flower offload core for the ICE driver. It parses kernel `flow_cls_offload` rules into `ice_tc_flower_fltr`, converts matches into `ice_adv_lkup_elem[]`, chooses switch actions, programs/removes advanced switch rules, and replays them after reset.
- Important symbols/configuration: `ice_tc_count_lkups()` and `ice_tc_fill_rules()` are the rule-construction center; `ice_parse_cls_flower()` and helpers (`ice_tc_set_ipv4/ipv6`, `ice_tc_set_port`, `ice_parse_tunnel_attr`) translate dissector keys into bit flags from `ice_tc_lib.h`; `ice_eswitch_add_tc_fltr()` vs `ice_add_tc_flower_adv_fltr()` split switchdev/eswitch and regular advanced filtering paths; special LLDP handling uses `ice_is_fltr_pf_tx_lldp()`, `ice_pass_vf_tx_lldp()`, `ice_drop_vf_tx_lldp()`.
- Dependencies: heavy coupling to kernel flow dissector/action APIs, netdevice tunnel helpers (`netif_is_vxlan`, `netif_is_pfcp`, etc.), ICE HW rule programming (`ice_add_adv_rule`, `ice_rem_adv_rule_by_id`), metadata helpers (`ice_rule_add_*_metadata`), and VSI/PF/eswitch structures.
- Integration role: this is the translation layer between Linux TC semantics and hardware switch recipes. It also ties TC actions to VSI topology, ADQ queues/traffic classes, representor/uplink routing, and persistent filter bookkeeping via `pf->tc_flower_fltr_list`.
- Risks: lookup count must exactly match fill behavior or rule creation aborts; several unsupported combinations are rejected late by flag checks; direction inversion for representors is subtle; PFCP is treated as “non-tunneled” in some paths; ADQ implicitly injects DMAC matches, which can surprise rule behavior; LLDP rules have side effects on VF forwarding state.
- Study notes: trace the add path in order: `ice_add_cls_flower()` -> `ice_add_tc_fltr()` -> parse match -> parse action -> `ice_add_switch_fltr()` -> hardware add. For deletion/replay, focus on stored `rid/rule_id/dest_vsi_handle` and the LLDP special cases.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tc_lib.h`
- Purpose: shared definitions for TC flower offload state and flags.
- Important symbols/configuration: `ICE_TC_FLWR_FIELD_*` bitmask defines the driver’s normalized match vocabulary; `struct ice_tc_flower_fltr` stores parsed headers, tunnel metadata, action, hardware rule IDs, and extack pointer; `struct ice_tc_flower_lyr_2_4_hdrs` is the compact L2/L3/L4 key/mask container; `ice_is_chnl_fltr()` and `ice_is_forward_action()` are small policy helpers.
- Dependencies: relies on ICE types such as `enum ice_sw_fwd_act_type`, `struct ice_vsi`, `ICE_CHNL_START_TC`, and kernel types from PFCP/GTP/network headers.
- Integration role: establishes the ABI between parsing code, action selection, ADQ/eswitch logic, and hardware programming code in `ice_tc_lib.c`.
- Risks: flag space is dense and positional; adding fields requires synchronized updates to lookup counting, rule filling, parsing, and validation; `tunnel_type` is a raw `u8`, so correctness depends on consistent enum use elsewhere.
- Study notes: use this header as the legend when reading `ice_tc_lib.c`; the field flags explain nearly every branch in rule counting/filling.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_trace.h`
- Purpose: defines ftrace tracepoints for runtime observation of queue activity, DIM tuning, Tx/Rx processing, timestamping, eswitch bridge events, and switch rule stats.
- Important symbols/configuration: `ice_trace()` and `ice_trace_enabled()` macros abstract the tracepoint names; reusable event classes (`ice_rx_dim_template`, `ice_tx_template`, `ice_rx_template`, `ice_xmit_template`, etc.) generate multiple concrete events; `TRACE_INCLUDE_FILE` is set explicitly because the file lives outside the normal trace include tree.
- Dependencies: Linux tracepoint infrastructure and driver structs referenced in TP fields (`ice_q_vector`, `ice_tx_ring`, `ice_esw_br_fdb_entry`, `ice_switch_info`, etc.); includes `ice_eswitch_br.h` for bridge-related event payloads.
- Integration role: gives low-overhead diagnostics hooks used by fast-path code such as `ice_clean_tx_irq`, `ice_clean_rx_irq`, and `ice_xmit_frame_ring`.
- Risks: TP fields dereference nested pointers like `q_vector->rx.rx_ring->netdev->name`; callers must only trace valid live objects. Trace format stability matters for tooling, and pointer-heavy output is mainly for debugging rather than user-facing observability.
- Study notes: map call sites in `ice_txrx.c` to the corresponding event definitions here; that shows which fast-path phases the driver authors considered worth instrumenting.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tspll.c`
- Purpose: configures the TSPLL/CGU clocking used by PTP and SyncE-related features on supported ICE MACs.
- Important symbols/configuration: `e82x_tspll_params[]` is the main frequency programming table; `ice_tspll_cfg_e82x()` and `ice_tspll_cfg_e825c()` implement MAC-specific register sequences; `ice_tspll_init()` validates firmware-provided capabilities, disables sticky lock bits, programs TSPLL, and retries with TCXO fallback; E825C-only helpers manage bypass mux and SyncE divider programming.
- Dependencies: ICE HW register accessors (`ice_read_cgu_reg`, `ice_write_cgu_reg`), register field macros from PTP/CGU headers, `hw->func_caps.ts_func_info`, `hw->mac_type`, and link speed from `hw->port_info->phy.link_info`.
- Integration role: bridges firmware capability data and low-level CGU register programming, and exposes small operational helpers for PTP/SyncE control paths elsewhere in the driver.
- Risks: register programming order is strict; failure to lock returns `-EBUSY`; supported frequency/source combinations are intentionally narrow, especially for `ICE_MAC_GENERIC_3K_E825` and TCXO cases; fallback logic changes both source and frequency, which can mask underlying platform issues while still restoring service.
- Study notes: separate E82x and E825C flows mentally. The code is mostly a register-sequencing state machine with validation and logging around it.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tspll.h`
- Purpose: public TSPLL declarations and shared CGU constants.
- Important symbols/configuration: `struct ice_tspll_params_e82x` describes the per-frequency PLL divisors used in `ice_tspll.c`; constants like `ICE_CGU_REF_CLK_BYP0_DIV`, `ICE_TSPLL_CK_REFCLKFREQ_E825`, and `ICE_TSPLL_FBDIV_INTGR_E825` encode hardware programming values; prototypes export init, PPS output, bypass mux, and SyncE divider functions.
- Dependencies: ICE core types such as `struct ice_hw` and `enum ice_synce_clk`.
- Integration role: thin interface layer between TSPLL implementation and the rest of the driver.
- Risks: values are hardware-specific magic numbers; misuse outside the supported MAC families would fail at runtime rather than via type checking.
- Study notes: read alongside `ice_tspll.c`; this header is mostly the constant catalog for that implementation.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_txrx.c`
- Purpose: main Tx/Rx datapath implementation, including descriptor-ring lifecycle, NAPI polling, skb/XDP transmit, Rx buffer refill, Flow Director dummy packet programming, and timestamp ring support.
- Important symbols/configuration: `ice_clean_tx_irq()` and `ice_clean_rx_irq()` are the fast-path cleanup loops; `ice_xmit_frame_ring()` is the main skb transmit path, with `ice_tso()`, `ice_tx_csum()`, `ice_tstamp()`, and `ice_tx_map()` assembling descriptors; `ice_napi_poll()` coordinates Tx cleanup, Rx processing, DIM updates, and interrupt re-enable; ring alloc/free helpers (`ice_setup_*`, `ice_free_*`, `ice_clean_*`) manage DMA memory and software state.
- Dependencies: Linux networking core (`sk_buff`, NAPI, BQL, XDP, page_pool/libeth, checksum helpers), ICE tracing, eswitch hooks, XSK zero-copy helpers, PTP timestamp infrastructure, and ring/helper APIs from `ice_txrx_lib.*`.
- Integration role: this is the core data plane between ICE hardware descriptor rings and the Linux stack. It also handles special auxiliary queues like Flow Director control queues and Tx timestamp rings.
- Risks: many paths depend on exact descriptor accounting and ordering barriers (`wmb`, `dma_rmb`, `smp_*`); `ice_clean_tx_irq()` prefetches `tx_buf->skb->users` before type checks, so invariants around ring content matter; XDP, TSO, tunneled checksums, and timestamp rings all add stateful branches to a latency-sensitive path; Tx linearization rules encode hardware scatter/gather limits and are easy to regress.
- Study notes: read by pipeline stage: ring setup/teardown, Rx refill/clean, Tx clean, Tx build/send. The offload path is layered: VLAN prep -> TSO -> checksum -> eswitch/timestamp context -> DMA mapping.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_txrx.h`
- Purpose: central Tx/Rx data structures, flags, constants, and exported datapath APIs.
- Important symbols/configuration: descriptor/ring sizing macros (`ICE_DESC_UNUSED`, `DESC_NEEDED`, `ICE_MAX_DATA_PER_TXD*`); `struct ice_tx_buf`, `struct ice_rx_ring`, `struct ice_tx_ring`, `struct ice_tstamp_ring`, and `struct ice_ring_stats`; Tx/XDP result flags and ring flag enums; iterator macros `ice_for_each_rx_ring` / `ice_for_each_tx_ring`.
- Dependencies: ICE hardware types from `ice_type.h`, libeth XDP/Rx types, Linux DMA unmap helper macros, NAPI/XDP/RCU/page_pool-related kernel types.
- Integration role: defines the in-memory contract used by `ice_txrx.c`, `ice_txrx_lib.c`, and likely other queue-management code.
- Risks: packed bitfields and cacheline grouping imply layout sensitivity; `ICE_DESC_UNUSED` and queue-threshold macros are fundamental correctness assumptions; buffer `type` drives cleanup behavior, so any mismatch between producer and consumer paths can leak or free the wrong object.
- Study notes: this header is the map for the datapath. Understand `ice_tx_buf` first, then the Rx/Tx ring structs, then the descriptor budgeting macros.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_txrx_lib.c`
- Purpose: shared Tx/Rx helper library used by the datapath for descriptor publication, skb field decoding, XDP completion, and XDP metadata export.
- Important symbols/configuration: `ice_release_rx_desc()` batches Rx tail updates on 8-descriptor boundaries; `ice_process_skb_fields()` applies RSS hash, protocol selection for multidev/eswitch, checksum state, and PTP RX timestamps; XDP support centers on `__ice_xmit_xdp_ring()`, `ice_clean_xdp_irq()`, and `ice_finalize_xdp_rx()`; `ice_xdp_md_ops` exposes RX timestamp/hash/VLAN hints.
- Dependencies: libeth/libie packet-type parsing, XDP core APIs, ICE PTP helpers, eswitch target resolution, DMA APIs, and ring/descriptor types from `ice_txrx.h`.
- Integration role: keeps generic packet post-processing and XDP ring handling out of `ice_txrx.c`, while providing reusable primitives for both normal and XDP-specific receive/transmit flows.
- Risks: XDP cleanup depends on `tx_buf->type` discipline similar to the skb path; `ice_release_rx_desc()` intentionally hides low 3 tail bits, so callers must tolerate delayed hardware notification; RX checksum decisions depend on descriptor format (`rxdid`) and decoded packet type.
- Study notes: if studying XDP support, pair this file with `ice_run_xdp()` and `ice_clean_rx_irq()` in `ice_txrx.c`. For normal Rx, focus on how descriptor metadata becomes skb metadata here.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_txrx_lib.h`
- Purpose: inline datapath helpers plus prototypes shared between the main Tx/Rx code and helper library.
- Important symbols/configuration: `ice_test_staterr()` abstracts descriptor status-bit tests; `ice_is_non_eop()` detects multi-buffer packets and increments stats; `ice_build_ctob()` and `ice_build_tstamp_desc()` format hardware descriptor words; `ice_get_vlan_tci()`, `ice_xdp_ring_update_tail()`, and `ice_set_rs_bit()` are hot-path utilities.
- Dependencies: ICE descriptor bit macros and ring types from `ice.h`/`ice_txrx.h`.
- Integration role: concentrates tiny, performance-sensitive helpers that are called frequently from Rx/Tx paths.
- Risks: these inlines encode hardware descriptor layout directly; any descriptor format change must update them atomically with producers/consumers. `ice_set_rs_bit()` assumes at least one produced descriptor exists behind `next_to_use`.
- Study notes: these helpers are small but foundational. When reading the fast path, resolve them early to avoid losing track of descriptor semantics.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_type.h`
- Purpose: master hardware/driver type and constant header for the ICE driver family.
- Important symbols/configuration: defines core enums (`ice_mac_type`, `ice_vsi_type`, `ice_sw_fwd_act_type`, `ice_tspll_freq`, `ice_clk_src`), capability structs (`ice_hw_func_caps`, `ice_hw_dev_caps`), QoS/DCB state, scheduler structures, PTP/TSPLL capability containers, and the central `struct ice_hw`.
- Dependencies: pulls in most autogenerated and subsystem headers (`ice_hw_autogen.h`, control queue, LAN Tx/Rx, protocol types, VLAN mode, firmware logging, DSCP support).
- Integration role: foundational type system shared across the entire driver; the files in this subset consume it for switch actions, MAC selection, PTP clock source/frequency, queue topology, QoS, and hardware capability checks.
- Risks: this is a high-coupling header with many transitive dependencies and broad rebuild impact; enum growth or field layout changes can ripple widely. Some fields are raw bitmaps/bitfields and rely on disciplined synchronization outside the type definitions.
- Study notes: for this subset, the most relevant parts are `enum ice_sw_fwd_act_type`, `enum ice_mac_type`, `enum ice_tspll_freq`, `enum ice_clk_src`, `struct ice_hw`, `struct ice_port_info`, and the QoS/link-speed fields used by TC/TSPLL/TxRx code.
