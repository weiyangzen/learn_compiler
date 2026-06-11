## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_mirror.c`
- Purpose: manages the small hardware mirror-probe pool (`SPX5_MIRROR_PROBE_MAX` = 3) for TC matchall mirroring, including probe allocation, source-port membership, monitor-port programming, and stats reporting.
- Important symbols: `sparx5_mirror_get()` picks a reusable/free probe; `sparx5_mirror_add()`/`sparx5_mirror_del()` program ANA/QFWD registers; direction is encoded as `SPX5_MIRROR_INGRESS`/`SPX5_MIRROR_EGRESS`; monitor-port registers are offset by `SPX5_QFWD_MP_OFFSET`.
- Dependencies: low-level register accessors `spx5_rd/spx5_rmw`, chip variant check `is_sparx5()`, TC bookkeeping type `struct sparx5_mall_entry`, and `sparx5_get_stats64()` / `flow_stats_update()`.
- Integration role: this is the hardware backend used by matchall `FLOW_ACTION_MIRRED` in `sparx5_tc_matchall.c`; the selected probe index is stored in `entry->mirror.idx`.
- Risks: only 3 probes exist; probe reuse is constrained to same direction+monitor port; source port cannot also be a monitor port; membership bitmaps assume “front ports” and split across 32-bit registers; stats are derived from whole-port RX/TX deltas, not dedicated mirror counters.
- Study notes: deletion disables direction and sets the monitor port to `n_ports` as a sentinel; `sparx5_mirror_port_add/del()` use `do_div()` to choose low/high bitmap register.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_netdev.c`
- Purpose: netdevice-facing glue for Sparx5 ports, covering IFH construction helpers, `ndo_*` handlers, netdev creation/registration, MAC address updates, and timestamp ioctl plumbing.
- Important symbols: `__ifh_encode_bitfield()` writes arbitrary IFH bit ranges into a 36-byte header; `sparx5_set_port_ifh*()` populate injection metadata; `sparx5_port_netdev_ops` exposes open/stop/xmit/TC/PTP hooks.
- Dependencies: phylink APIs, PHY power/reset helpers, MAC table helpers (`sparx5_mact_forget/learn`), port TX path `sparx5_port_xmit_impl`, ethtool ops, and TC/PTP entry points from other driver files.
- Integration role: creates one `struct net_device` per hardware port via `sparx5_create_netdev()`, then registers/unregisters them during device lifetime; this is the public Linux netdev surface for the switch ports.
- Risks: IFH encoding is manual and position-sensitive; open/stop paths must keep phylink and SerDes power sequencing consistent; destroy path stops ports under RTNL and only tears down phylink, not the netdev allocation itself.
- Study notes: IFH field widths differ between Sparx5 and lan969x paths (`is_sparx5()` branches); parent-ID is derived from `base_mac`; multicast sync is skipped for bridged ports.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_packet.c`
- Purpose: manual CPU extraction/injection path for frames, including IFH parsing, RX IRQ handling, TX injection, queue-watermark recovery, and manual mode setup.
- Important symbols: extraction tokens `XTR_EOF_*`, `XTR_ABORT`, `XTR_ESCAPE`; `sparx5_xtr_grp()` drains one extracted frame; `sparx5_inject()` writes IFH+payload to the injection FIFO; `sparx5_port_xmit_impl()` is the main TX path and PTP hook point.
- Dependencies: queue/status registers from `sparx5_main_regs.h`, PTP helpers (`sparx5_ptp_*`), IFH constructors from `sparx5_netdev.c`, FDMA ops from `sparx5->data->ops`, and net stack SKB helpers.
- Integration role: provides the software fallback when FDMA is unavailable and services extracted CPU traffic via `sparx5_xtr_handler()`; also arms per-port `inj_timer` from netdev registration.
- Risks: RX allocates `mtu + ETH_HLEN`, so unexpectedly large extracted frames rely on hardware sizing assumptions; EOF/status decoding depends on `STATUS_WORD_POS == 1`; lan969x and Sparx5 diverge in SKB/stat ownership after TX.
- Study notes: `sparx5_ifh_parse()` only extracts source port and a truncated timestamp; bridge-member packets are marked `offload_fwd_mark`; injection watermark stalls stop the TX queue and rely on `hrtimer` to clear hardware counters.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_pgid.c`
- Purpose: simple PGID allocator/mapper for multicast and reserved packet-group IDs.
- Important symbols: `sparx5_pgid_init()` marks all PGIDs free then reserves IDs up through `PGID_CPU`; `sparx5_pgid_alloc_mcast()` allocates from the multicast region; `sparx5_get_pgid()` maps logical PGID enums to hardware indices by offsetting with `n_ports`.
- Dependencies: `sparx5->data->consts->n_pgids/n_ports` and `spx5->pgid_map[]` storage in main driver state.
- Integration role: used by switchdev MDB/flooding code and any logic that needs a hardware destination mask group separate from physical ports.
- Risks: allocator is linear and global; `sparx5_pgid_free()` rejects reserved or already-free IDs but does not validate semantic type beyond that; logical-to-hardware mapping depends on the convention that PGIDs live after port numbers.
- Study notes: the comment says multicast starts at 65 and first 7 are reserved; the actual start index is delegated through `PGID_MCAST_START` plus `sparx5_get_pgid()`.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_phylink.c`
- Purpose: phylink MAC/PCS callbacks for selecting PCS, reporting link state, and pushing negotiated settings into Sparx5 port configuration.
- Important symbols: `sparx5_phylink_mac_select_pcs()` chooses PCS only for SerDes-based interfaces; `sparx5_pcs_get_state()` converts hardware status to `phylink_link_state`; `sparx5_pcs_config()` builds a `sparx5_port_config` from advertised abilities.
- Dependencies: phylink/phylink_pcs APIs, `sparx5_get_port_status()`, `sparx5_port_pcs_set()`, `sparx5_port_config()`, and interface classification helpers like `sparx5_is_baser()`.
- Integration role: bridges Linux phylink negotiation to the driver’s internal port/PCS programming model; `sparx5_port_open()` in netdev code relies on these callbacks.
- Risks: `mac_config`/`mac_link_down`/`pcs_aneg_restart` are placeholders, so behavior depends heavily on `pcs_config` and `mac_link_up`; `conf.inband` logic treats both `PHYLINK_PCS_NEG_INBAND_DISABLED` and `_ENABLED` as inband on the PCS side.
- Study notes: `port_conf_has_changed()` is a shallow field comparison used to skip redundant PCS reprogramming; Base-R media is inferred from `advertising` containing `FIBRE` vs defaulting to DAC.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_police.c`
- Purpose: programs service policers backed by SDLB/leaky-bucket hardware.
- Important symbols: `sparx5_policer_service_conf_set()` computes `pup_tokens`, `max_pup_tokens`, and threshold from requested rate/burst and the selected SDLB group; `sparx5_policer_conf_set()` currently dispatches only `SPX5_POL_SERVICE`.
- Dependencies: SDLB group metadata from `sparx5->data->ops->get_sdlb_group()`, token conversion helpers from `sparx5_sdlb.c`, and ANA_AC_SDLB register fields.
- Integration role: used by PSFP flow-meter setup in `sparx5_psfp.c` after a suitable SDLB group is selected.
- Risks: unsupported policer types silently return 0 rather than erroring; rate is converted from kbit to bit/s via `* 1000`, so caller units must stay consistent with the rest of the driver.
- Study notes: burst threshold is `DIV_ROUND_UP(burst, g->min_burst)`, so group burst granularity materially affects installed configuration.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_pool.c`
- Purpose: tiny reference-counted pool allocator used for IDs that can be shared by user-visible indices.
- Important symbols: `sparx5_pool_get()` allocates the first free entry; `sparx5_pool_put()` decrements refcount; `sparx5_pool_get_with_idx()` either reuses an entry with matching `idx` or allocates a free one and records that `idx`.
- Dependencies: only `struct sparx5_pool_entry` layout from headers not shown here; no hardware access.
- Integration role: backing allocator for PSFP stream filters, stream gates, and flow meters in `sparx5_psfp.c`.
- Risks: `size` is passed in but ID-to-index conversion does not bounds-check in `pool_put()`; pools are plain static arrays with no visible locking here, so concurrency safety depends on callers.
- Study notes: pool IDs are 1-based externally (`idx_to_id`/`id_to_idx`), which matches PSFP code paths that treat hardware/resource ID 0 specially.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_port.c`
- Purpose: core port/PCS/MAC configuration engine: link-status decode, interface/speed validation, device switching between low/high-speed blocks, flow control, SerDes setup, initialization, and QoS classifier/rewrite programming.
- Important symbols: `sparx5_get_port_status()` dispatches between DEV2G5 and SFI/Base-R status readers; `sparx5_port_verify_speed()` enforces interface/speed compatibility; `sparx5_port_pcs_set()` handles device switch + disable + PCS programming; `sparx5_port_config()` applies runtime MAC/queue settings; `sparx5_port_init()` performs one-time per-port hardware setup.
- Dependencies: extensive register programming via `spx5_*`; variant ops from `sparx5->data->ops`; PHY helpers (`phy_set_media/speed/reset/mode_ext`); inline helpers from `sparx5_port.h`; QoS register definitions for PCP/DSCP mapping.
- Integration role: central hardware programming backend used by phylink, netdev open/stop, and switch initialization; QoS functions support port-level QoS configuration surfaces.
- Risks: many branches depend on port class and chip variant, so wrong `ops` tables would misprogram hardware; disable/flush sequence is timing-sensitive and polls shared queue resources; some comments and conditions suggest tricky cases around QSGMII, Base-R switching, and shadow devices.
- Study notes: `sparx5_port_fifo_sz()` derives stop-watermark from core clock and a per-port taxi-distance table; `sparx5_port_max_tags_set()` configures both DEV2G5 and DEV10G MAC tag awareness; QoS rewrite paths program both ingress classification and egress remarking tables.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_port.h`
- Purpose: port-facing public header with port-type helpers, device mapping helpers, status/QoS data structures, and function declarations for the port subsystem.
- Important symbols: inline classifiers `sparx5_port_is_{2g5,5g,10g,25g}`; device-target selection `sparx5_to_high_dev()` / `sparx5_to_pcs_dev()`; QoS map/container structs; `struct sparx5_port_status`.
- Dependencies: `sparx5_main.h` for core types and constants like `SPX5_PRIOS`.
- Integration role: shared contract between port, netdev, phylink, QoS, and other driver components; encodes how logical port numbers map onto hardware block families.
- Risks: `sparx5_port_is_rgmii()` is hardcoded `false`, so any future RGMII support requires replacing assumptions across callers; mapping helpers encode specific port-number topology and are easy to misuse on new silicon.
- Study notes: `sparx5_port_dev_index()` delegates to chip ops instead of using the static `sparx5_port_dev_mapping()` helper, suggesting variant-specific mapping overrides.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_psfp.c`
- Purpose: PSFP resource management and hardware programming for stream filters, stream gates, and flow meters.
- Important symbols: static pools `sparx5_psfp_{fm,sg,sf}_pool`; `sparx5_psfp_sg_add/del()`, `sparx5_psfp_sf_add/del()`, `sparx5_psfp_fm_add/del()`; `sparx5_isdx_conf_set()` binds ISDX to SFID/FMID; `sparx5_psfp_sg_config_change()` triggers admin-to-oper synchronization.
- Dependencies: pool helpers, policer/SDLB code, time calculation from `sparx5_new_base_time()`, and TSN/ISDX-related ANA registers.
- Integration role: used by TC flower PSFP actions (`FLOW_ACTION_GATE`, `FLOW_ACTION_POLICE`) to allocate shared hardware objects and stitch them into classification via ISDX.
- Risks: pools are file-static globals, so their lifecycle is shared across all driver instances in this translation unit; SG/FM reuse is index-based and reference-counted, so delete ordering matters; SG config-change wait only logs timeout with `pr_debug`.
- Study notes: `sparx5_psfp_ipv_to_ips()` encodes internal priority selector by setting bit 3 when `ipv > 0`; gate entry intervals are programmed cumulatively because hardware expects cumulative time.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_ptp.c`
- Purpose: PTP clock/timestamp implementation for Sparx5, including PHC registration, hardware time read/write/adjust, RX/TX timestamp handling, and timestamp classification for outgoing packets.
- Important symbols: `sparx5_ptp_hwtstamp_set/get()`, `sparx5_ptp_txtstamp_request/release()`, `sparx5_ptp_irq_handler()`, `sparx5_ptp_gettime64()/settime64()/adjtime()/adjfine()`, and helpers computing nominal TOD increment / 1ppm adjustment from `coreclock`.
- Dependencies: Linux PTP stack, packet PTP classifier/parser, rewrite/timestamp registers, per-port SKB queues, and netdev TX path cooperation from `sparx5_packet.c`.
- Integration role: enables hardware timestamp offload for ports and exposes multiple PHCs (`SPARX5_PHC_COUNT`); TX path writes timestamp metadata into IFH and later matches hardware completions back to queued SKBs.
- Risks: bridge-member ports reject PTP enablement due to duplicate-forwarding concerns; TX timestamp bookkeeping uses shared counters/IDs and assumes in-order enough cleanup; `sparx5_ptp_txtstamp_release()` decrements `port->ts_id`, which is simple but fragile if reuse/order assumptions change.
- Study notes: RX timestamp reconstruction combines a live PHC read with a partial hardware timestamp; negative nanosecond encoding is handled explicitly in `gettime64`; PHC nominal increment programming toggles `PTP_CLKCFG_DIS` around writes.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_qos.c`
- Purpose: QoS scheduler/shaper support: base-time normalization for TAS/PSFP, leak-group management for token-bucket shaping, DWRR/ETS programming, and top-level QoS init.
- Important symbols: `sparx5_new_base_time()` ensures gate base_time is in the future; internal leak-group helpers manage cyclic linked lists of scheduler elements; `sparx5_tc_tbf_add/del()` translate TBF to HSCH CIR settings; `sparx5_tc_ets_add/del()` translate ETS weights to DWRR costs.
- Dependencies: HSCH hardware registers, global `layers[]` state, TC offload parameter structs, DCB init, and PSFP init.
- Integration role: invoked from `sparx5_tc.c` qdisc offload handlers and during overall QoS initialization; provides the shaping backend for per-port and per-queue schedulers.
- Risks: leak-group state is global static and driver-instance-agnostic; shaping resource bookkeeping walks hardware-linked lists and assumes they are well-formed; `sparx5_lg_get_group_by_rate()` uses per-layer precomputed caps and returns `-1` instead of errno-style codes.
- Study notes: DWRR priorities are reversed because Sparx5 prefers higher indexes; leak-group resolution is derived from hardware leak time, so configured TBF rates are quantized.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_qos.h`
- Purpose: public QoS/traffic-control header defining scheduler constants, shaper/DWRR structs, and exported QoS/TC helper prototypes.
- Important symbols: scheduler geometry (`SPX5_HSCH_LAYER_CNT`, `SPX5_HSCH_L{0,1,2}_SE_CNT`), leak-group count, rate/burst limits, `SPX5_HSCH_L0_GET_IDX(port, queue)`, `struct sparx5_shaper`, `struct sparx5_lg`, `struct sparx5_dwrr`.
- Dependencies: `struct sparx5` / `struct sparx5_port` from main headers and Linux `net_device`.
- Integration role: shared interface between generic TC plumbing (`sparx5_tc.c`) and the scheduler implementation in `sparx5_qos.c`.
- Risks: hardcoded scheduler geometry and limits are ABI-like assumptions for the rest of the driver; callers must convert units correctly before passing TBF/policer values.
- Study notes: shaping burst units are 4096-byte cells (`SPX5_SE_BURST_UNIT`), and hardware DWRR costs are capped at 31.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_regs.c`
- Purpose: autogenerated register metadata tables mapping enum IDs to target sizes, base addresses, counts, group sizes, and field positions/sizes.
- Important symbols: exported arrays `sparx5_tsize`, `sparx5_raddr`, `sparx5_rcnt`, `sparx5_gaddr`, `sparx5_gcnt`, `sparx5_gsize`, `sparx5_fpos`, `sparx5_fsize`.
- Dependencies: paired header `sparx5_regs.h`; consumers are the register access macro layer elsewhere in the driver.
- Integration role: this is binary-tooling relevant generated data that decouples register macros from hardcoded numeric literals and likely supports chip-specific address composition.
- Risks: generation timestamp/commit prove this is machine-generated, so manual edits would likely be overwritten; any mismatch with silicon or macro consumers would corrupt register accesses broadly.
- Study notes: values expose useful hardware scale facts, e.g. 70-ish ported resources, 1024 TSN SF configs, and 7-bit `FRMC_PORT_VAL` field width for monitor ports.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_regs.h`
- Purpose: autogenerated enum definitions and extern declarations for the register metadata tables in `sparx5_regs.c`.
- Important symbols: enum namespaces `sparx5_{tsize,raddr,rcnt,gaddr,gcnt,gsize,fpos,fsize}_enum` plus extern table declarations.
- Dependencies: included by code needing symbolic indices into the generated metadata arrays.
- Integration role: stable compile-time interface for the autogenerated register database; keeps consumer code symbolic instead of embedding raw offsets and bit widths.
- Risks: enum ordering is part of the implicit ABI with `sparx5_regs.c`; reordering without regenerating both sides would break every lookup.
- Study notes: comments make clear these enums are not the raw register addresses, but indices into platform-specific descriptor tables.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_sdlb.c`
- Purpose: SDLB/leaky-bucket group management for service policers and PSFP flow meters.
- Important symbols: global `sdlb_groups[]` presets max rates/burst/frame size; `sparx5_sdlb_pup_token_get()` converts rate to tokens; linked-list helpers manage LB membership per group; `sparx5_sdlb_group_get_by_rate()` picks a group with spare capacity; `sparx5_sdlb_group_init()` programs group-wide intervals and thresholds.
- Dependencies: ANA_AC_SDLB registers, chip clock-period helper, and variant ops for retrieving group records.
- Integration role: policer/PSFP code uses this as the hardware resource layer for per-flow metering; group init is called from `sparx5_psfp_init()`.
- Risks: `sparx5_sdlb_group_get_count()` counts links until self-loop and returns count excluding the terminal element, so capacity logic must match that convention; group selection returns the first group where `rate_bps < max_rate`, not `<=`, which matters at exact limits.
- Study notes: group membership is represented as hardware-linked circular lists; enabling/disabling a group is just toggling PUP enable after relinking first/next pointers.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_switchdev.c`
- Purpose: switchdev and netdevice notifier integration for bridge membership, bridge flags/STP state, VLAN/MDB offload, FDB event handling, and multicast-router behavior.
- Important symbols: `sparx5_port_attr_set()` handles bridge attrs; `sparx5_port_bridge_join/leave()` move a port between standalone and hardware-bridge modes; MDB helpers allocate/free `struct sparx5_mdb_entry` with multicast PGIDs; ordered workqueue `sparx5_owq` serializes FDB add/del processing.
- Dependencies: Linux switchdev/netdevice notifier APIs, MAC table helpers, VLAN helpers, PGID allocator/update helpers, and bridge state bitmaps kept in `struct sparx5`.
- Integration role: this is the main control-plane offload layer for Linux bridging on Sparx5 ports.
- Risks: only one hardware bridge is supported (`hw_bridge_dev` singleton); MDB bookkeeping mixes list state, PGID masks, and CPU-copy state and depends on correct locking; workqueue is global static rather than per-device.
- Study notes: non-bridged port MACs are learned to `PGID_CPU`; bridge-member multicast sync to CPU is disabled unless explicitly requested; IP multicast flood masks are adjusted separately from generic multicast flood to account for mrouter ports.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc.c`
- Purpose: top-level TC offload dispatcher for clsact blocks and supported qdiscs (`mqprio`, `tbf`, `ets`).
- Important symbols: static callback list `sparx5_block_cb_list`; `sparx5_tc_setup_block()` binds ingress/egress callbacks; `sparx5_tc_get_layer_and_idx()` maps qdisc parent handles to scheduler layer/SE index; `sparx5_port_setup_tc()` is the ndo entry.
- Dependencies: matchall and flower handlers from `sparx5_tc_{matchall,flower}.c`, QoS helpers from `sparx5_qos.c`, and Linux flow block / qdisc offload APIs.
- Integration role: netdev `ndo_setup_tc` funnels all TC configuration through this file before reaching VCAP or QoS backends.
- Risks: only specific binder types and qdiscs are supported; root vs queue-handle mapping is hardcoded; ETS validation requires reversed `priomap` and nonzero weights for DWRR bands.
- Study notes: TBF on `TC_H_ROOT` maps to layer 2 port scheduler, while child queue handles map to layer 0 queue scheduler elements.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc.h`
- Purpose: TC-facing public header defining offload action enums for Sparx5 VCAP/ES0 encoding plus exported flower/matchall/setup entry points.
- Important symbols: enums for port-mask mode, forwarding select, outer/inner VLAN tag behaviors, TPID/VID/PCP/DEI selectors; prototypes `sparx5_port_setup_tc()`, `sparx5_tc_matchall()`, `sparx5_tc_flower()`.
- Dependencies: Linux flow offload, packet classifier, and netdevice headers.
- Integration role: shared vocabulary between generic TC entry code and the VCAP action-encoding logic in flower handling.
- Risks: these enums are hardware semantic encodings; misuse would silently program wrong VCAP actions rather than fail at compile time.
- Study notes: most enums map directly onto ES0/IS2 action fields used later in `sparx5_tc_flower.c`.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc_flower.c`
- Purpose: full flower offload implementation on top of the Microchip VCAP API, including dissector parsing, keyset selection/templates, action validation/encoding, PSFP action setup, multi-rule expansion, stats, and teardown.
- Important symbols: `sparx5_tc_use_dissectors()` dispatches per-dissector handlers; `sparx5_tc_flower_action_check()` validates action sets and goto rules; `sparx5_tc_select_protocol_keyset()` intersects rule-required and port-supported keysets; `sparx5_tc_flower_replace()/destroy()/stats()` implement the main command paths; template support is in `sparx5_tc_flower_template_*()`.
- Dependencies: VCAP core/client APIs, `vcap_tc` helpers, `sparx5_vcap_impl` port keyset helpers, PSFP/policer code, and Linux flower/tc action structs.
- Integration role: this is the programmable classifier/action engine for TC flower filters across Sparx5 VCAP stages and chains.
- Risks: complexity is high and behavior depends on VCAP stage (`IS0/IS2/ES0/ES2`), port keyset config, and chain topology; some errors use generic codes (`-ENOENT`, `-EPROTO`) after multi-step selection; PSFP resources are attached only to the first rule in a cookie-linked set, so destroy ordering assumptions matter.
- Study notes: `ETH_P_ALL` can expand into multiple hardware rules via wildcarded type/keyset selection; templates simplify keyset selection by pinning a per-chain keyset; VLAN action support is limited to ES0; trap/redirect/mirror support is stage-specific.

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc_matchall.c`
- Purpose: TC matchall offload for two actions only: hardware mirroring and VCAP lookup enable/disable via `goto`.
- Important symbols: `sparx5_tc_matchall_replace()` enforces a single action, allocates `sparx5_mall_entry`, and dispatches to `sparx5_mirror_add()` or `vcap_enable_lookups()`; `sparx5_tc_matchall_destroy()` and `sparx5_tc_matchall_stats()` use the stored `mall_entries` list.
- Dependencies: `sparx5_mirror.c` for mirror programming, VCAP lookup-enable API, and `struct sparx5_mall_entry` storage in main driver state.
- Integration role: provides coarse, per-port matchall offload distinct from flower’s structured rule programming.
- Risks: only one action per filter is allowed; mirror stats are port-derived, not per-flow counters; on mirror-add errors the function returns without freeing the just-allocated `mall_entry`, which looks like a leak in the visible code.
- Study notes: `FLOW_ACTION_GOTO` here is not rule chaining inside flower; it appears to enable classifier lookups for a chain on the port and is tracked by cookie for later disable.
