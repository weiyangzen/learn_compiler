## `sources/bpf-next/net/sched/act_meta_mark.c`
- Purpose: tiny IFE metadata module for `skb->mark`; `skbmark_encode()`, `skbmark_decode()`, and `skbmark_check()` bridge TC IFE metadata to the skb mark field, with module init/exit registering `ife_skbmark_ops`.
- Important symbols/deps: `tcf_meta_ops ife_skbmark_ops` uses `IFE_META_SKBMARK`, `NLA_U32`, and shared helpers from `<net/tc_act/tc_ife.h>` such as `ife_encode_meta_u32()`, `ife_check_meta_u32()`, `ife_validate_meta_u32()`, and generic alloc/release helpers.
- Risks/study notes: decode does a raw `*(u32 *)data` and ignores `len`, so correctness depends on framework validation; endianness is explicit via `ntohl()`. Compare with the similar `skbprio`/`tcindex` modules to understand which `tcf_meta_ops` hooks are optional vs explicitly supplied.

## `sources/bpf-next/net/sched/act_meta_skbprio.c`
- Purpose: IFE metadata adapter for `skb->priority`; it serializes/deserializes the skb priority field and exposes it as metadata name `skbprio`.
- Important symbols/deps: `ife_prio_ops` uses `IFE_META_PRIO`, `NLA_U32`, `skbprio_check()/encode()/decode()`, and shared IFE helpers `ife_get_meta_u32()` / `ife_alloc_meta_u32()`, then registers with `register_ife_op()`.
- Risks/study notes: same raw cast / ignored `len` pattern as the other metadata modules, with `ntohl()` handling byte order. Notably this ops table omits `validate` and `release`, unlike `act_meta_mark.c` and `act_meta_skbtcindex.c`; that is a useful interface detail to confirm in the common IFE layer.

## `sources/bpf-next/net/sched/act_meta_skbtcindex.c`
- Purpose: IFE metadata module for `skb->tc_index`, mapping the 16-bit classifier index into IFE metadata.
- Important symbols/deps: `ife_skbtcindex_ops` uses `IFE_META_TCINDEX`, `NLA_U16`, `ife_encode_meta_u16()`, `ife_check_meta_u16()`, `ife_get_meta_u16()`, `ife_alloc_meta_u16()`, `ife_validate_meta_u16()`, and generic release logic.
- Risks/study notes: encode reads `skb->tc_index` into a `u32` but serializes with the 16-bit helper, so truncation is intentional to the metadata ABI; decode uses `ntohs()`. Alias string is `"tcindex"` while `.name` is `"tc_index"`.

## `sources/bpf-next/net/sched/act_mirred.c`
- Purpose: full TC mirror/redirect action implementation, supporting egress/ingress mirror and redirect to either a single device or a block of ports; runtime forwarding is centered in `tcf_mirred_act()` and `tcf_mirred_to_dev()`.
- Important symbols/deps: `tcf_mirred_init()` parses `TCA_MIRRED_PARMS` plus optional `TCA_MIRRED_BLOCKID`; `tcf_mirred_to_dev()` handles loop checks, clone-vs-reinsert, conntrack reset, dst dropping, header position fixes, and actual forwarding via `dev_queue_xmit()`, `netif_rx()`, or `netif_receive_skb()`. Device lifetime is managed with RCU, `netdev_put()`, and a global `mirred_list` plus `NETDEV_UNREGISTER` notifier.
- Risks/study notes: loop prevention is split between same-dev ingress/egress checks and per-CPU `sched_mirred_nest` recursion limits; bugs here would be catastrophic. Block redirect has special “mirror all but redirect last” behavior. Offload support maps only canonical mirror/redirect modes to `FLOW_ACTION_*`, so study both control-plane validation and data-path forwarding together.

## `sources/bpf-next/net/sched/act_mpls.c`
- Purpose: MPLS TC action implementing POP, PUSH, MAC_PUSH, MODIFY, and DEC_TTL; the data path is `tcf_mpls_act()`, and label-stack entry synthesis is isolated in `tcf_mpls_get_lse()`.
- Important symbols/deps: netlink validation in `tcf_mpls_init()` enforces action-specific attribute matrices; default TTL is taken from `net->mpls.default_ttl` when available or falls back to `255`. The action uses `skb_mpls_pop()`, `skb_mpls_push()`, `skb_mpls_update_lse()`, and `skb_mpls_dec_ttl()`, with params swapped by RCU through `m->mpls_p`.
- Risks/study notes: ingress temporarily pushes back the MAC header before MPLS helpers run, then restores state afterward. `MAC_PUSH` and `DEC_TTL` are explicitly not offloadable. Study the difference between `PUSH` vs `MAC_PUSH` and the `set_bos` logic in `tcf_mpls_get_lse()`.

## `sources/bpf-next/net/sched/act_nat.c`
- Purpose: stateless IPv4 NAT action that rewrites source or destination addresses based on a mask, then repairs transport checksums for TCP/UDP and selected ICMP error payloads.
- Important symbols/deps: `tcf_nat_init()` stores `old_addr`, `new_addr`, `mask`, direction flags, and control action in an RCU-replaced `tcf_nat_parms`; `tcf_nat_act()` uses `ip_hdr()`, `inet_proto_csum_replace4()`, and `csum_replace4()` to rewrite headers.
- Risks/study notes: only IPv4 is handled here; ICMP inner-header fixup is partial and explicitly marked `/* XXX Fix up the inner checksums. */`. Nonmatching fragmented non-ICMP packets bypass transport fixups. The address match expression `!((old_addr ^ addr) & mask)` is the key condition to understand.

## `sources/bpf-next/net/sched/act_pedit.c`
- Purpose: generic packet editor for arbitrary 32-bit field modification, with optional extended key metadata selecting header type and command (`SET`/`ADD`).
- Important symbols/deps: `tcf_pedit_init()` parses legacy `TCA_PEDIT_PARMS` or extended `TCA_PEDIT_PARMS_EX`, duplicates `tc_pedit_key[]`, parses `TCA_PEDIT_KEYS_EX`, sanitizes shifts, and precomputes `tcfp_off_max_hint`. Runtime editing in `tcf_pedit_act()` resolves header bases via `pedit_skb_hdr_offset()` / `pedit_l4_skb_offset()`, supports dynamic offsets via `offmask`/`at`, and writes back through `skb_store_bits()` when necessary.
- Risks/study notes: bounds logic is nontrivial and failures do not drop by default; the code increments overlimit stats and returns the configured control action. Offload only supports homogeneous command sets on the “probe” path. This file is a good place to study TC’s legacy-vs-extended netlink compatibility patterns.

## `sources/bpf-next/net/sched/act_police.c`
- Purpose: token-bucket policer action supporting byte-rate, peak-rate, EWMA average-rate, and packet-per-second policing, with separate configured actions for conforming and exceeding traffic.
- Important symbols/deps: `tcf_police_init()` parses `TCA_POLICE_TBF` plus optional rate tables, 64-bit rates, packet-rate attrs, and fallback result; it precomputes `psched_ratecfg`/`psched_ppscfg` into `tcf_police_params`. `tcf_police_act()` combines estimator checks, MTU validation, and token accounting under `tcfp_lock`.
- Risks/study notes: byte-rate and packet-rate modes are mutually exclusive, and fallback `goto chain` is forbidden. The action path is subtle: `p->action` is the exceed/default action, while `p->tcfp_result` is returned on conform. Offload translation is rich but only for actions that map cleanly to `FLOW_ACTION_*`.

## `sources/bpf-next/net/sched/act_sample.c`
- Purpose: probabilistic packet sampling action integrating TC with the `psample` subsystem; packets are sampled with probability `1 / rate`.
- Important symbols/deps: `tcf_sample_init()` requires `TCA_SAMPLE_RATE` and `TCA_SAMPLE_PSAMPLE_GROUP`, resolves a `psample_group`, and optionally stores truncation state. `tcf_sample_act()` builds `psample_metadata`, copies `user_cookie` if present, fixes up ingress MAC visibility for a restricted set of device types, and calls `psample_sample_packet()`.
- Risks/study notes: replace handling only sets `truncate`/`trunc_size` when the attr is present, so absence on replace may leave previous truncation behavior intact. Device-type gating in `tcf_sample_dev_ok_push()` matters because ingress temporarily pushes the MAC header only for devices where that is meaningful. Offload support passes the resolved `psample_group` by reference-counted getter.

## `sources/bpf-next/net/sched/act_simple.c`
- Purpose: minimal example TC action; it stores a short string policy and logs `"string_packetcount"` on each packet.
- Important symbols/deps: `tcf_simp_init()` wires standard action allocation/replacement, `alloc_defdata()` bounds the user string to `SIMP_MAX_DATA`, and `reset_policy()` updates the action plus string. Runtime is just `tcf_simp_act()` printing via `pr_info()`.
- Risks/study notes: this is pedagogical, not production-oriented; per-packet logging is noisy and expensive. It uses locked `bstats_update()` rather than the newer per-CPU stats pattern seen elsewhere. Useful as the smallest reference for TC action lifecycle, dump format, and custom payload cleanup.

## `sources/bpf-next/net/sched/act_skbedit.c`
- Purpose: metadata-only skb editor for priority, queue mapping, mark, packet type, and “inherit DS field into priority”.
- Important symbols/deps: `tcf_skbedit_init()` parses independent attrs plus `TCA_SKBEDIT_FLAGS`, validates pkt type and queue-mapping range hashing (`SKBEDIT_F_TXQ_SKBHASH`), rejects RX-side software queue-mapping unless `skip_sw`, and stores settings in `tcf_skbedit_params`. `tcf_skbedit_act()` applies edits in sequence, using `ipv4_get_dsfield()` / `ipv6_get_dsfield()` and `skb_set_queue_mapping()`.
- Risks/study notes: software supports combining several flags, but offload setup is effectively one-mode-at-a-time and rejects TX queue mapping / inherit-dsfield. Mark editing defaults to mask `0xffffffff` unless a mask attr is supplied. Study the distinction between `is_tcf_skbedit_tx_queue_mapping()` and `is_tcf_skbedit_rx_queue_mapping()` in offload behavior.

## `sources/bpf-next/net/sched/act_skbmod.c`
- Purpose: edits skb data rather than metadata: destination/source MAC, EtherType, MAC swap, or ECN CE marking.
- Important symbols/deps: `tcf_skbmod_init()` parses MAC / EtherType attrs plus mode flags from `tc_skbmod`, collapses them into one allowed flag class, and swaps params via RCU. `tcf_skbmod_act()` computes the maximum writable header span, enforces writability with `skb_ensure_writable()`, then updates Ethernet headers or calls `INET_ECN_set_ce()`.
- Risks/study notes: ECN mode is IP-only; MAC-edit modes are Ethernet-only and otherwise silently no-op via `goto out`. Flag precedence is important: `SKBMOD_F_SWAPMAC` or `SKBMOD_F_ECN` in `parm->flags` override the attribute-derived combination. No hardware offload mapping is provided here.

## `sources/bpf-next/net/sched/act_tunnel_key.c`
- Purpose: attaches or releases tunnel metadata (`metadata_dst`) on an skb, enabling TC to drive encapsulation metadata for tunnels such as Geneve, VXLAN, and ERSPAN.
- Important symbols/deps: `tunnel_key_init()` parses tunnel key attrs, validates action mode, builds IPv4/IPv6 metadata via `__ip_tun_set_dst()` / `__ipv6_tun_set_dst()`, optionally initializes dst cache, and loads nested option blobs through `tunnel_key_copy_*_opt()` and `tunnel_key_opts_set()`. Runtime `tunnel_key_act()` either drops existing dst metadata or replaces it with a cloned metadata dst.
- Risks/study notes: options parsing is strict: only one option family may be present and total encoded length must stay within `IP_TUNNEL_OPTS_MAX`. Cleanup paths are resource-sensitive because `dst_release()` is required for SET actions. Study the two-pass option handling: first compute `opts_len`, then populate the metadata blob.

## `sources/bpf-next/net/sched/act_vlan.c`
- Purpose: VLAN/Ethernet header manipulation action supporting VLAN POP/PUSH/MODIFY and raw Ethernet POP_ETH/PUSH_ETH.
- Important symbols/deps: `tcf_vlan_act()` does ingress MAC-header restoration before calling VLAN helpers, handles both hw-accelerated and in-payload tags in MODIFY mode, and resets MAC length before returning. `tcf_vlan_init()` validates action-specific attrs, VID range, allowed protocols (`802.1Q` / `802.1AD`), and required source/destination MACs for `PUSH_ETH`.
- Risks/study notes: MODIFY is a no-op when no VLAN tag is present; PUSH forces `tcfv_push_prio_exists` true even if priority attr was omitted, which affects dump/offload serialization. Offload mapping is comprehensive, including `FLOW_ACTION_VLAN_PUSH_ETH` and `POP_ETH`.

## `sources/bpf-next/net/sched/bpf_qdisc.c`
- Purpose: enables `struct_ops` BPF implementations of `Qdisc_ops`, including registration, verifier rules, per-qdisc private data, prologue/epilogue injection, and qdisc-specific kfunc exposure.
- Important symbols/deps: verifier hooks `bpf_qdisc_is_valid_access()`, `bpf_qdisc_btf_struct_access()`, `bpf_qdisc_gen_prologue()`, and `bpf_qdisc_gen_epilogue()` restrict context and member access and inject hidden init/reset/destroy helpers. Exposed kfuncs include `bpf_skb_get_hash()`, `bpf_kfree_skb()`, `bpf_qdisc_skb_drop()`, `bpf_qdisc_watchdog_schedule()`, and `bpf_qdisc_bstats_update()`, filtered by attached `Qdisc_ops` member via `bpf_qdisc_kfunc_filter()`.
- Risks/study notes: supported writable/readable object surface is intentionally tiny (`Qdisc.limit`, queue length, qstats, `sk_buff.tstamp`, qdisc cb private bytes), so verifier behavior is central to correctness. `bpf_qdisc_init_prologue()` only allows root or `mq` parents and initializes the embedded watchdog stored in `struct bpf_sched_data`. Study `init_member()` as the ABI bridge: it forces `priv_size`, injects `peek = qdisc_peek_dequeued`, and validates/copies the qdisc name before `register_qdisc()`.
