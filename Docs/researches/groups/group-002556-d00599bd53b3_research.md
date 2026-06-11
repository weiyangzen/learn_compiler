## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/reporter_rx.c`
- `Purpose:` RX-side `devlink_health_reporter` implementation for mlx5e; handles RX timeouts, RQ/ICOSQ error CQEs, diagnostics, and resource dumps.
- `Key symbols:` `mlx5e_rx_reporter_err_icosq_cqe_recover()`, `mlx5e_rx_reporter_err_rq_cqe_recover()`, `mlx5e_rx_reporter_timeout_recover()`, `mlx5e_rx_reporter_diagnose()`, `mlx5e_reporter_rx_timeout()/rq_cqe_err()/icosq_cqe_err()`, `mlx5_rx_reporter_ops`. `rq_sw_state_type_name[]` is compile-time checked against `MLX5E_NUM_RQ_STATES`.
- `Dependencies / integration:` Builds devlink fmsg output via helpers from `health.h`; touches RQ/SQ/CQ/EQ/PTP/RSS state, RX resources (`mlx5e_rx_res_*`), and uses core FW queries like `mlx5_core_query_rq/sq_state`. Recovery paths synchronize with channel open/close using `netdev_trylock`, `state_lock`, and `icosq_recovery_lock`.
- `Risks / study notes:` Recovery is stateful and lock-sensitive; failure paths clear `RECOVERING` bits manually, so mismatched transitions are a likely bug surface. Diagnostics intentionally include both SW and HW queue state plus resource dumps; this file is a good entry point for RX fault handling semantics.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/reporter_tx.c`
- `Purpose:` TX-side health reporter for SQ timeout/error recovery, diagnostics, and queue dumps, including PTP TX SQ recovery.
- `Key symbols:` `mlx5e_tx_reporter_err_cqe_recover()`, `mlx5e_tx_reporter_timeout_recover()`, `mlx5e_tx_reporter_ptpsq_unhealthy_recover()`, `mlx5e_reporter_tx_err_cqe()/tx_timeout()/tx_ptpsq_unhealthy()`, `mlx5_tx_reporter_ops`. `sq_sw_state_type_name[]` is checked against `MLX5E_NUM_SQ_STATES`.
- `Dependencies / integration:` Uses `netdev_trylock()` for reopen-safe recovery, firmware SQ state queries, `mlx5e_health_sq_to_ready()`, channel reopen helpers, and PTP channel re-open paths. Devlink diagnose output walks all channels/TCs and optional PTP SQs.
- `Risks / study notes:` Timeout recovery can fall back from EQ recovery to full channel reopen, then mark SQ disabled on failure. `mlx5e_tx_timeout_ctx.status` is overloaded (`0`, `1`, or error), so callers must interpret it carefully.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rqt.c`
- `Purpose:` RQT (Receive Queue Table) creation, sizing, initialization, and redirection logic for direct and RSS/indirect receive steering.
- `Key symbols:` `mlx5e_rqt_init_direct()/indir()`, `mlx5e_rqt_redirect_direct()/indir()`, `mlx5e_rqt_size()`, `mlx5e_calc_indir_rqns()`, `mlx5e_rss_params_indir_init_uniform()`. Supports optional cross-vHCA RQ entries via `vhca_ids`.
- `Dependencies / integration:` Encodes HW command buffers with `MLX5_SET/ADDR_OF` and calls `mlx5_core_create/modify/destroy_rqt`. RSS hashing mode matters: XOR uses `mlx5e_bits_invert()` to permute indirection indices.
- `Risks / study notes:` `vhca_ids` require `cross_vhca_rqt` capability and range validation; failures return `-EOPNOTSUPP`/`-EINVAL`. Indirection tables are only checked against `num_rqns` at runtime, so bad ethtool input or driver bugs surface here.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rqt.h`
- `Purpose:` Public RQT/RSS indirection API for the mlx5e RX stack.
- `Key symbols:` `struct mlx5e_rss_params_indir`, `struct mlx5e_rqt`, `MLX5E_INDIR_MIN_RQT_SIZE`, getters and init/redirect helpers.
- `Dependencies / integration:` Included by RSS and RX resource code; abstracts HW RQT object lifetime from higher-level RX steering code.
- `Risks / study notes:` `size` in `struct mlx5e_rqt` is used as an invariant during redirect; callers must keep `indir->max_table_size` aligned with the allocated RQT size.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rss.c`
- `Purpose:` Owns mlx5e RSS contexts: hash parameters, indirection table, indirect TIRs, backing RQT, enable/disable, and runtime reconfiguration.
- `Key symbols:` `struct mlx5e_rss`, `rss_default_config[]`, `mlx5e_rss_init()/cleanup()`, `mlx5e_rss_enable()/disable()`, `mlx5e_rss_set_rxfh()`, `mlx5e_rss_set_hash_fields()`, `mlx5e_rss_obtain_tirn()`. Refcounting allows shared RSS contexts.
- `Dependencies / integration:` Builds TIRs using `mlx5e_tir_builder_*`, stores traffic-type-specific hash fields, redirects the RQT via `rqt.c`, and exposes TIRNs to RX resource / flow-steering users. Optional inner RSS depends on `params.inner_ft_support`.
- `Risks / study notes:` `mlx5e_rss_set_rxfh()` applies partial state changes in-memory before HW programming, then rolls back by copying a saved clone if RQT redirect fails. Hash-field updates can partially succeed between outer and inner TIRs; code attempts rollback but explicitly documents revert failure risk.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rss.h`
- `Purpose:` Header for RSS context lifecycle and configuration APIs.
- `Key symbols:` `enum mlx5e_rss_init_type`, `struct mlx5e_rss_init_params`, `struct mlx5e_rss_params`, getters/setters for RXFH, hash fields, TIR lookup, and refcount helpers.
- `Dependencies / integration:` Bridges RX resources, channels, and flow-steering code to the underlying RSS implementation.
- `Risks / study notes:` API separates “init without TIRs” vs full TIR creation; lazy-TIR users must expect `mlx5e_rss_valid_tir()` to be false until first obtain/create.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rx_res.c`
- `Purpose:` Top-level RX resource manager: owns default/additional RSS contexts, per-channel direct RQTs/TIRs, optional PTP direct TIR/RQT, and packet-merge state.
- `Key symbols:` `struct mlx5e_rx_res`, `mlx5e_rx_res_create()/destroy()`, `mlx5e_rx_res_channels_activate()/deactivate()`, `mlx5e_rx_res_rss_*`, `mlx5e_rx_res_packet_merge_set_param()`, `mlx5e_rx_res_tls_tir_create()`.
- `Dependencies / integration:` Uses `rss.c`, `rqt.c`, TIR builders, channel query helpers (`mlx5e_channels_get_*_rqn`), and feature flags such as `INNER_FT`, `PTP`, `MULTI_VHCA`, `SELF_LB_BLOCK`.
- `Risks / study notes:` Activation order matters: populate `rss_rqns`, enable RSS, then redirect per-channel direct RQTs. Multi-vHCA mode threads `vhca_ids` through all RQT operations; packet-merge updates are protected by `pkt_merge_param_sem` because TIR creation/modification reads that state concurrently.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rx_res.h`
- `Purpose:` Public RX resource API and feature bitmap definitions.
- `Key symbols:` `MLX5E_MAX_NUM_RSS`, `enum mlx5e_rx_res_features`, create/destroy/activate/configure/TIR getter functions.
- `Dependencies / integration:` Consumers include channel management, diagnostics, TLS offload, and RSS control paths.
- `Risks / study notes:` The header declares `bool mlx5_rx_res_rss_inner_ft_support(struct mlx5e_rx_res *res);` but no implementation is visible in this subset; worth checking elsewhere if tracing callers.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/selq.c`
- `Purpose:` Implements TX queue selection policy (`ndo_select_queue`) across regular queues, multi-TC UP mapping, PTP queues, and optional HTB class offload.
- `Key symbols:` `struct mlx5e_selq_params`, `mlx5e_selq_init()/cleanup()/prepare_params()/prepare_htb()/apply()`, `mlx5e_select_queue()`, `mlx5e_select_ptpsq()`, `mlx5e_select_htb_queue()`.
- `Dependencies / integration:` Uses RCU to swap active queue-selection parameters without blocking datapath readers; integrates with DCB trust state, VLAN priority, PTP SQ enablement, and HTB queue mapping.
- `Risks / study notes:` `mlx5e_selq_cleanup()` intentionally swaps in `NULL`/freed state via `mlx5e_selq_apply()` after marking prepared; the surrounding comments imply this supports teardown edge cases, but it is subtle. Queue normalization helpers are critical because `netdev_pick_tx()` can return special-queue indices.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/selq.h`
- `Purpose:` Declares queue-selection state and helpers.
- `Key symbols:` `struct mlx5e_selq`, `mlx5e_txq_to_ch_ix()`, `mlx5e_txq_to_ch_ix_htb()`, public prepare/apply API.
- `Dependencies / integration:` Inline mapping helpers are used by `mlx5e_select_queue()` to normalize `netdev_pick_tx()` results.
- `Risks / study notes:` `mlx5e_txq_to_ch_ix_htb()` has a fast path for large HTB queue index ranges using modulus; behavior differs intentionally from the simple subtraction loop.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/accept.c`
- `Purpose:` TC action parser for `FLOW_ACTION_ACCEPT`.
- `Key symbols:` `tc_act_parse_accept()`, `mlx5e_tc_act_accept`.
- `Dependencies / integration:` Sets `MLX5_FLOW_CONTEXT_ACTION_FWD_DEST` and an internal `MLX5_ATTR_FLAG_ACCEPT`; consumed through the generic action dispatch table.
- `Risks / study notes:` Accept is treated as terminating in the action descriptor; later parsing should stop here.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/act.c`
- `Purpose:` Central action-dispatch table for TC offload parsing, with separate action maps for FDB and NIC namespaces.
- `Key symbols:` `tc_acts_fdb[]`, `tc_acts_nic[]`, `mlx5e_tc_act_get()`, `mlx5e_tc_act_init_parse_state()`, `mlx5e_tc_act_post_parse()`, `mlx5e_tc_act_set_next_post_act()`.
- `Dependencies / integration:` Every TC action parser hangs off these arrays; post-parse walks the same action list and calls optional callbacks. Post-action chaining relies on `post_act.c`.
- `Risks / study notes:` Namespace split is important: e.g. `FLOW_ACTION_REDIRECT` maps to `mirred` in FDB but `mirred_nic` in NIC mode. Missing table entries simply return `NULL`, so unsupported actions fail higher up.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/act.h`
- `Purpose:` Shared TC action parser interface and parse-state definition.
- `Key symbols:` `struct mlx5e_tc_act_parse_state`, `struct mlx5e_tc_act`, optional hooks (`can_offload`, `parse_action`, `post_parse`, `offload_action`, `stats_action`, `get_branch_ctrl`, etc.).
- `Dependencies / integration:` Parse state carries cross-action context like encap/decap/MPLS flags, tunnel info, CT private state, ifindex list, and branch-control data for police.
- `Risks / study notes:` Several action parsers mutate shared booleans in `parse_state`; action ordering is semantically significant and bugs often come from unexpected parser interactions.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/csum.c`
- `Purpose:` Validates checksum-update actions for TC offload.
- `Key symbols:` `csum_offload_supported()`, `tc_act_can_offload_csum()`, `mlx5e_tc_act_csum`.
- `Dependencies / integration:` Requires `MOD_HDR` to already be present and only supports IPv4/TCP/UDP checksum flags.
- `Risks / study notes:` Parser itself is a no-op; all semantics are validation-only. Ordering with pedit matters because csum without prior header rewrite is rejected.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/ct.c`
- `Purpose:` Connection-tracking TC action integration.
- `Key symbols:` `tc_act_can_offload_ct()`, `tc_act_parse_ct()`, `tc_act_post_parse_ct()`, `tc_act_is_multi_table_act_ct()`, `mlx5e_tc_act_ct`.
- `Dependencies / integration:` Delegates most semantics to `mlx5_tc_ct_parse_action()` and `mlx5_tc_ct_flow_offload()`. For eswitch flows, resets split bookkeeping to restart destination collection after CT.
- `Risks / study notes:` Commit as the final action is explicitly rejected. `CLEAR` is treated differently from normal CT for multi-table and “missable” behavior.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/drop.c`
- `Purpose:` TC drop parser.
- `Key symbols:` `tc_act_parse_drop()`, `mlx5e_tc_act_drop`.
- `Dependencies / integration:` Sets `MLX5_FLOW_CONTEXT_ACTION_DROP`.
- `Risks / study notes:` Marked terminating; any later actions are semantically irrelevant.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/goto.c`
- `Purpose:` Validates and parses `goto chain` actions.
- `Key symbols:` `validate_goto_chain()`, `tc_act_can_offload_goto()`, `tc_act_parse_goto()`, `tc_act_post_parse_goto()`.
- `Dependencies / integration:` Reads chain capabilities from eswitch or NIC chain managers, checks reformat/decap interaction, and sets `attr->dest_chain`.
- `Risks / study notes:` Backward-chain support is capability-dependent. Decap+goto and NIC mirroring+goto are rejected in post-parse, so action combinations matter beyond individual validation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mark.c`
- `Purpose:` NIC-side `skbedit mark` offload.
- `Key symbols:` `tc_act_can_offload_mark()`, `tc_act_parse_mark()`, `mlx5e_tc_act_mark`.
- `Dependencies / integration:` Writes the mark into `attr->nic_attr->flow_tag` and forwards to destination.
- `Risks / study notes:` Only 16-bit marks are accepted via `MLX5E_TC_FLOW_ID_MASK`; higher bits are rejected.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mirred.c`
- `Purpose:` FDB redirect/mirror parser for eswitch forwarding, including encap, VLAN devices, OVS internal ports, LAG/uplink handling, and multi-destination bookkeeping.
- `Key symbols:` `tc_act_can_offload_mirred()`, `parse_mirred_encap()`, `parse_mirred()`, `parse_mirred_ovs_master()`, `mlx5e_tc_act_mirred`, `mlx5e_tc_act_redirect`.
- `Dependencies / integration:` Talks to VLAN rewrite helpers, tunnel encap state, eswitch rep validation, internal-port forwarding, LAG helpers, and destination-array population in `esw_attr`.
- `Risks / study notes:` This is one of the densest action parsers: output-device duplication, MPLS prerequisites, same-switch validation, uplink special cases, and action ordering all interact. `redirect` is terminating while `mirred` is not, though both share parsing.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mirred_nic.c`
- `Purpose:` NIC-namespace redirect to another mlx5 netdev on the same hardware, used for hairpin-like forwarding.
- `Key symbols:` `tc_act_can_offload_mirred_nic()`, `tc_act_parse_mirred_nic()`, `mlx5e_tc_act_mirred_nic`.
- `Dependencies / integration:` Requires same `netdev_ops` and same HW device; sets `HAIRPIN` flow flag and stores `mirred_ifindex[0]`.
- `Risks / study notes:` Only `FLOW_ACTION_REDIRECT` is supported here, not generic mirroring.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mpls.c`
- `Purpose:` MPLS push/pop action validation and parse-state mutation.
- `Key symbols:` `tc_act_can_offload_mpls_push()/pop()`, `copy_mpls_info()`, `tc_act_parse_mpls_push()/pop()`.
- `Dependencies / integration:` Push requires FDB `reformat_l2_to_l3_tunnel` capability and MPLS UC proto. Pop sets packet reformat and `L3_TO_L2_DECAP` flow flag for later VLAN-ETH push handling.
- `Risks / study notes:` Supported combinations are narrow: pop must be first or follow decap on bareudp; downstream mirred/VLAN logic consumes the parse-state flags.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/pedit.c`
- `Purpose:` Parses TC pedit/add actions into mlx5 modify-header action state.
- `Key symbols:` `pedit_header_offsets[]`, `set_pedit_val()`, `mlx5e_tc_act_pedit_parse_action()`, `tc_act_parse_pedit()`, `mlx5e_tc_act_pedit`.
- `Dependencies / integration:` Uses `parse_attr->hdrs` as a software accumulator; requires mod-header capability in the target namespace. For FDB flows, resets split bookkeeping after modification.
- `Risks / study notes:` Double-writing the same header word is rejected by overlapping mask detection. Legacy/unspecified pedit format is not supported.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/pedit.h`
- `Purpose:` Pedit header-layout definitions and parser prototype.
- `Key symbols:` `struct pedit_headers`, `struct pedit_headers_action`.
- `Dependencies / integration:` Shared with VLAN-mangle and generic TC pedit parsing.
- `Risks / study notes:` Layout must match how offsets are interpreted in `pedit.c`; any header-structure drift would break offload encoding.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/police.c`
- `Purpose:` TC police/meter offload parser plus action-object lifecycle hooks.
- `Key symbols:` `police_act_validate()`, `fill_meter_params_from_act()`, `tc_act_parse_police()`, `tc_act_police_offload()/destroy()/stats()`, `tc_act_police_get_branch_ctrl()`.
- `Dependencies / integration:` Consumes flow-meter infrastructure (`meter.c`) and exposes branch-control semantics for conform/exceed paths. MTU policing uses match-ranges; rate policing uses ASO execution.
- `Risks / study notes:` Unsupported fields (`peakrate`, `avrate`, `overhead`) are hard rejected. Destroy path intentionally drops two references to the meter handle: one for lookup, one for persistent ownership.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/ptype.c`
- `Purpose:` Parses `skbedit ptype`.
- `Key symbols:` `tc_act_parse_ptype()`, `mlx5e_tc_act_ptype`.
- `Dependencies / integration:` Only sets `parse_state->ptype_host`; used later by redirect-to-ingress internal-port validation.
- `Risks / study notes:` Only `PACKET_HOST` is supported.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/redirect_ingress.c`
- `Purpose:` Offloads redirect-to-internal-port-ingress actions for OVS internal ports.
- `Key symbols:` `tc_act_can_offload_redirect_ingress()`, `tc_act_parse_redirect_ingress()`, `mlx5e_tc_act_redirect_ingress`.
- `Dependencies / integration:` Requires destination to be an OVS master, source not to be an internal port, and prior `ptype=host`. Uses `mlx5e_set_fwd_to_int_port_actions()`.
- `Risks / study notes:` Must be the sole destination (`out_count == 0`); this is a tightly constrained action form.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/sample.c`
- `Purpose:` Parses TC sample actions into mlx5-specific sample attributes.
- `Key symbols:` `tc_act_parse_sample()`, `mlx5e_tc_act_sample_is_multi_table()`, `mlx5e_tc_act_sample`.
- `Dependencies / integration:` Marks flow as `SAMPLE`, stores `rate/group_num/trunc_size`, and decides whether multi-table handling is required based on `reg_c_preserve` or decap.
- `Risks / study notes:` The parser only records intent; the real translation happens in `tc/sample.c`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/sample.h`
- `Purpose:` Declaration for sample-action multi-table test helper.
- `Key symbols:` `mlx5e_tc_act_sample_is_multi_table()`.
- `Dependencies / integration:` Used by both the parser and sample-offload implementation.
- `Risks / study notes:` Capability gating here affects whether post-action tables or per-vport default tables are used later.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/trap.c`
- `Purpose:` Parser for trap-to-slow-path action.
- `Key symbols:` `tc_act_parse_trap()`, `mlx5e_tc_act_trap`.
- `Dependencies / integration:` Sets destination FT to `mlx5_eswitch_get_slow_fdb()`.
- `Risks / study notes:` Not marked terminating here, so overall parser behavior depends on higher-level flow rules.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/tun.c`
- `Purpose:` Tunnel encap/decap parse-state handling.
- `Key symbols:` `tc_act_can_offload_tun_encap()`, `tc_act_parse_tun_encap()`, `tc_act_parse_tun_decap()`.
- `Dependencies / integration:` Stores `act->tunnel` in parse state and flips `encap`/`decap` flags for later actions like mirred/goto/MPLS/sample.
- `Risks / study notes:` Encap validation only checks non-NULL tunnel attributes; deeper tunnel compatibility is deferred elsewhere.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan.c`
- `Purpose:` Parses VLAN push/pop and Ethernet push/pop actions, including helper paths for VLAN netdevices and priority-tag mode.
- `Key symbols:` `parse_tc_vlan_action()`, `mlx5e_tc_act_vlan_add_push_action()`, `mlx5e_tc_act_vlan_add_pop_action()`, `tc_act_parse_vlan()`, `tc_act_post_parse_vlan()`.
- `Dependencies / integration:` Updates `esw_attr` VLAN arrays and action bits, interacts with VLAN rewrite helper in `vlan_mangle.c`, and may replace pop with prio-tag rewrite if FW requires it.
- `Risks / study notes:` `parse_tc_vlan_action()` assumes `parse_state` may be `NULL` in helper paths, so only some cases are safe there. VLAN depth is capped by `MLX5_FS_VLAN_DEPTH`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan.h`
- `Purpose:` VLAN action helper declarations.
- `Key symbols:` push/pop/rewrite helper prototypes.
- `Dependencies / integration:` Used by mirred parsing and VLAN rewrite code.
- `Risks / study notes:` Rewrite helper operates through mod-header infrastructure, not native VLAN action bits.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan_mangle.c`
- `Purpose:` Implements VLAN VID rewrite via pedit-based mod-header actions.
- `Key symbols:` `mlx5e_tc_act_vlan_add_rewrite_action()`, `tc_act_parse_vlan_mangle()`, `mlx5e_tc_act_vlan_mangle`.
- `Dependencies / integration:` Requires a VLAN match in the flow spec, reuses pedit parsing against `struct vlan_ethhdr`, and resets split bookkeeping for FDB flows.
- `Risks / study notes:` Only VID rewrite is supported; priority change is rejected unless it matches existing match criteria exactly.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act_stats.c`
- `Purpose:` Tracks per-TC-action software-visible stats by mapping TC action cookies to mlx5 flow counters.
- `Key symbols:` `struct mlx5e_tc_act_stats_handle`, `struct mlx5e_tc_act_stats`, `mlx5e_tc_act_stats_add_flow()/del_flow()/fill_stats()`.
- `Dependencies / integration:` Uses `rhashtable`, RCU, and cached `mlx5_fc` counters. Flows opt in via `USE_ACT_STATS` and carry `tc_act_cookies`.
- `Risks / study notes:` Duplicate cookies within a flow are deduplicated only by checking against `last_cookie`, which assumes adjacent identical IDs. Deletion is lock-protected, but stat reads update `lastbytes/lastpackets` under RCU without extra locking.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act_stats.h`
- `Purpose:` Public API for action-stat tracking.
- `Key symbols:` create/free/add/del/fill functions for `mlx5e_tc_act_stats_handle`.
- `Dependencies / integration:` Used by TC offload control plane when per-action stats are enabled.
- `Risks / study notes:` The handle is opaque; lifetime must outlive all tracked flows.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs.h`
- `Purpose:` Abstract interface for CT flow steering backends.
- `Key symbols:` `struct mlx5_ct_fs`, `struct mlx5_ct_fs_rule`, `struct mlx5_ct_fs_ops`, backend getters for DMFS/SMFS/HMFS.
- `Dependencies / integration:` CT code selects an ops implementation depending on steering mode and kernel config.
- `Risks / study notes:` `priv_data[]` is a flexible payload sized by `ops->priv_size`; backend init code must match allocation discipline elsewhere.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_dmfs.c`
- `Purpose:` DMFS backend for CT rule programming using the regular TC rule insertion path.
- `Key symbols:` `mlx5_ct_fs_dmfs_ct_rule_add()/del()/update()`, `dmfs_ops`.
- `Dependencies / integration:` Stores the returned `mlx5_flow_handle` plus `attr` so it can replace or delete rules later using `mlx5_tc_rule_insert/delete`.
- `Risks / study notes:` `init()`/`destroy()` are no-ops; all state is per-rule. Update is implemented as insert-new then delete-old, so failure leaves old rule intact.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_hmfs.c`
- `Purpose:` HMFS backend for CT offload using HWS BWC matchers/rules and shared HWS actions.
- `Key symbols:` `struct mlx5_ct_fs_hmfs`, `struct mlx5_ct_fs_hmfs_matcher`, `mlx5_ct_fs_hmfs_matcher_get()/put()`, `mlx5_ct_fs_hmfs_ct_rule_add()/del()/update()`.
- `Dependencies / integration:` Requires HWS-backed CT/NAT/post-CT tables; builds per-protocol/per-IP-version matchers and attaches counter/modify-header/fwd/last actions.
- `Risks / study notes:` Matcher index scheme is static (`ipv4 x {tcp,udp,gre}`), so protocol coverage is intentionally limited. Update only swaps rule actions, not the matcher, implying match shape is fixed after creation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_smfs.c`
- `Purpose:` SMFS backend for CT offload using DR matchers/rules/actions.
- `Key symbols:` `mlx5_ct_fs_smfs_fill_mask()`, matcher get/put helpers, `mlx5_ct_fs_smfs_ct_rule_add()/del()/update()`, `fs_smfs_ops`.
- `Dependencies / integration:` Builds protocol/IP-specific masks, creates a forwarding action to post-CT, and adds a per-rule counter action.
- `Risks / study notes:` Matcher priorities are allocated from gaps in a sorted used list; this preserves compact priority space but makes matcher reuse logic important. Update recreates the rule on the same matcher rather than modifying in place.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/int_port.c`
- `Purpose:` Internal-port offload registry for forwarding to/from OVS internal ports using metadata mappings and uplink RX restore rules.
- `Key symbols:` `struct mlx5e_tc_int_port`, `struct mlx5e_tc_int_port_priv`, `mlx5e_tc_int_port_get()/put()`, `mlx5e_tc_int_port_init_rep_rx()/cleanup_rep_rx()`, `mlx5e_tc_int_port_dev_fwd()`.
- `Dependencies / integration:` Requires eswitch metadata-match support plus `reg_c_preserve`; allocates metadata IDs via `mapping_ctx`, installs RX rules into uplink rep tables, and converts restore metadata back into a Linux netdev destination.
- `Risks / study notes:` `ul_rep_rx_ready` gates both allocation and lookup to avoid creating rules during uplink teardown. Cleanup only deletes RX rules and nulls pointers; the logical int-port objects remain until last ref is dropped.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/int_port.h`
- `Purpose:` Internal-port API and build-time stubs.
- `Key symbols:` `enum mlx5e_tc_int_port_type`, getters for metadata and flow source, init/cleanup/get/put/forward functions.
- `Dependencies / integration:` Consumers are TC action code and packet restore paths.
- `Risks / study notes:` In `!CONFIG_MLX5_CLS_ACT` builds, only a subset of stubbed helpers is visible here; callers must compile-conditionally avoid missing APIs from this subset.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/meter.c`
- `Purpose:` Flow-meter infrastructure backing TC police offload, including ASO object management, meter handle caching, stats counters, and parameter encoding.
- `Key symbols:` `mlx5e_tc_meter_modify()`, `mlx5e_tc_meter_get()/put()/update()/replace()`, `mlx5e_flow_meters_init()/cleanup()`, `mlx5e_tc_meter_get_stats()`. Internal ASO object packing uses CIR/CBS mantissa/exponent helpers.
- `Dependencies / integration:` Needs flow-meter ASO general-object capability, PD allocation, `mlx5_aso`, post-action support, and flow counters for act/drop accounting.
- `Risks / study notes:` Meter object lifetime is manual refcounting under `sync_lock`; misuse leaks counters or ASO slots. MTU-based police skips ASO allocation entirely, so code paths diverge significantly between rate and MTU policing.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/meter.h`
- `Purpose:` Meter-related public types and API.
- `Key symbols:` `enum mlx5e_flow_meter_mode`, `struct mlx5e_flow_meter_params`, `struct mlx5e_flow_meter_handle`, `struct mlx5e_meter_attr`.
- `Dependencies / integration:` Shared by police parsing and post-meter steering code.
- `Risks / study notes:` `mlx5e_flow_meter_get_base_id()` is only meaningful with CLS_ACT enabled; callers must tolerate stubbed `0`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_act.c`
- `Purpose:` Implements “post action” indirection: a separate flow table keyed by an allocated FTE ID register value, used to split original matching from later action execution.
- `Key symbols:` `struct mlx5e_post_act`, `struct mlx5e_post_act_handle`, `mlx5e_tc_post_act_init()/destroy()`, `mlx5e_tc_post_act_add()/del()`, `mlx5e_tc_post_act_offload()/unoffload()`, `mlx5e_tc_post_act_set_handle()`.
- `Dependencies / integration:` Requires global chain table support and flow-level ignore capability. Used by sample, meter branching, and action sequencing that needs an extra table hop.
- `Risks / study notes:` Post-action IDs come from an `xarray` limited by `MLX5_POST_ACTION_MASK`; exhaustion is possible. `post_attr` is normalized aggressively (`chain=0`, `prio=0`, `NO_IN_PORT`, no decap), so callers must not expect original placement semantics.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_act.h`
- `Purpose:` Public interface for post-action tables.
- `Key symbols:` lifecycle helpers, FT getter, and handle-to-register writer.
- `Dependencies / integration:` Consumed by sample and meter code when building multi-stage TC pipelines.
- `Risks / study notes:` `mlx5e_tc_post_act_set_handle()` depends on mod-header action space being available in the target namespace.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_meter.c`
- `Purpose:` Builds post-meter steering tables/rules for both rate/color-based policing and MTU-based branch tables.
- `Key symbols:` `struct mlx5e_post_meter_priv`, `mlx5e_post_meter_init()/cleanup()`, `mlx5e_post_meter_get_ft()/get_mtu_true_ft()/get_mtu_false_ft()`.
- `Dependencies / integration:` Uses unmanaged flow tables/groups, attaches either color-matching rules (`metadata_reg_c_5`) or trivial true/false MTU tables, and reuses counters from the underlying meter handle.
- `Risks / study notes:` Rate and MTU implementations have different table topologies; callers must branch on `enum mlx5e_post_meter_type`. Rule destruction order matters because attrs own offload metadata.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_meter.h`
- `Purpose:` Post-meter API and metadata register mapping definition.
- `Key symbols:` `packet_color_to_reg`, `enum mlx5e_post_meter_type`, FT getter prototypes.
- `Dependencies / integration:` Consumed by police/post-action orchestration.
- `Risks / study notes:` In disabled builds only MTU FT getters are stubbed in this snippet; full caller-side ifdefs likely live elsewhere.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/sample.c`
- `Purpose:` Implements actual TC sample offload translation using sampler objects, restore metadata, termination/default tables, optional post-action tables, and restore rules.
- `Key symbols:` `struct mlx5e_tc_psample`, `struct mlx5e_sampler`, `struct mlx5e_sample_restore`, `mlx5e_tc_sample_offload()/unoffload()`, `mlx5e_tc_sample_init()/cleanup()`, `mlx5e_tc_sample_skb()`.
- `Dependencies / integration:` Requires eswitch FDB sampler general objects, mapping infrastructure (`reg_c0_obj_pool`), restore rules, post-action support, and per-vport default tables when `reg_c_preserve` is unavailable. The long comment accurately documents the HW pipeline decomposition.
- `Risks / study notes:` Offload teardown order is explicitly constrained to avoid FW syndromes. Restore objects bundle sampling metadata plus tunnel ID, so restore/register handling is central to correctness.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/sample.h`
- `Purpose:` Sample-offload API and per-flow sample attribute definition.
- `Key symbols:` `struct mlx5e_sample_attr`, sample offload/init helpers, build-time stubs under `CONFIG_MLX5_TC_SAMPLE`.
- `Dependencies / integration:` Parsed sample actions fill this struct before `tc/sample.c` consumes it.
- `Risks / study notes:` `sample_flow` is an internal backpointer stored in the public attr struct; lifetime is tied to rule offload/unoffload.
