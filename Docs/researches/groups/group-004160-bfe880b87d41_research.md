## `sources/bpf-next/net/xfrm/xfrm_policy.c`
- Purpose: core SPD implementation for XFRM/IPsec policies. It owns policy allocation/destruction, selector matching, hash/tree indexing, socket policy support, outbound bundle creation, inbound policy verification, per-net init/teardown, and optional migration/audit plumbing.
- Important symbols:
  `xfrm_selector_match()` does AF-specific selector matching.
  `xfrm_policy_insert()/xfrm_policy_delete()/xfrm_policy_flush()` manage SPD contents.
  `xfrm_policy_lookup_bytype()/xfrm_policy_lookup()` are the main policy search paths.
  `xfrm_lookup_with_ifid()` is the outbound entrypoint that resolves policy, states, and bundles.
  `__xfrm_policy_check()` is the inbound/forward enforcement path against secpath and templates.
- Data structures/configuration: exact-policy hashes use `policy_bydst` and `policy_byidx`; inexact selectors use `xfrm_pol_inexact_bin` plus RB trees of `xfrm_pol_inexact_node`, keyed by `(net,type,family,dir,if_id)` in `xfrm_policy_inexact_table`. Ordering is by `priority`, then `pos` to preserve historical first-match behavior. Config gates materially change behavior: `CONFIG_XFRM_SUB_POLICY`, `CONFIG_XFRM_MIGRATE`, `CONFIG_XFRM_STATISTICS`, `CONFIG_XFRM_ESPINTCP`, IPv6/MIP6.
- Dependencies/integration: heavily coupled to `net->xfrm` per-net state, `xfrm_state_find()` / `xfrm_state_sort()` / `xfrm_state_mtu()`, AF hooks via `xfrm_policy_afinfo`, security hooks (`security_xfrm_*`), route/dst APIs, netfilter session decoding, device offload (`XFRM_DEV_OFFLOAD_PACKET`), KM notifications (`km_policy_expired`, `km_migrate`), and `xfrm_hash.h` hashing helpers.
- Integration role: this file is the bridge between abstract policy and actual packet handling. Outbound it turns flows into `xfrm_dst` bundles or dummy/queued routes; inbound it checks decoded flow metadata against policies and secpath/template requirements. It also exposes registration points (`xfrm_policy_register_afinfo`, `xfrm_if_register_cb`) used by AF-specific and interface-specific code.
- Risks: concurrency is intricate: RCU, seqcounts, timers, workqueues, and per-policy locks all interact. The inexact-tree merge/reinsert logic is correctness-sensitive. Packet-offload policies/states are intentionally list-head biased, so ordering bugs can silently change lookup results. Bundle lifetime/refcount handling and queue fallback (`DST_XFRM_QUEUE`) are also easy places for leaks or stale-route bugs.
- Study notes: trace three paths first: `xfrm_policy_insert()` for SPD population, `xfrm_lookup_with_ifid()` for outbound use, and `__xfrm_policy_check()` for inbound enforcement. The inexact policy tree comment near the top is the key mental model for non-exact selector lookups.

## `sources/bpf-next/net/xfrm/xfrm_proc.c`
- Purpose: exports per-net XFRM statistics to `/proc/net/xfrm_stat`.
- Important symbols: `xfrm_mib_list` defines the exported counter names/order; `xfrm_statistics_seq_show()` snapshots counters; `xfrm_proc_init()/xfrm_proc_fini()` create/remove the proc entry.
- Dependencies/configuration: depends on `net->mib.xfrm_statistics`, `snmp_get_cpu_field_batch_cnt()`, and `xfrm_state_update_stats(net)` to fold in device/offload-maintained state before printing.
- Integration role: read-only observability surface for many `XFRM_INC_STATS()` sites spread across policy, state, input, output, and replay code.
- Risks: output is best-effort, not a globally atomic snapshot; values can change while iterating, which is normal for proc stats. If callers forget to update device stats before reads, offload counters would drift, hence the explicit `xfrm_state_update_stats()`.
- Study notes: use this file as the name map for runtime counters when reading the larger XFRM codepaths.

## `sources/bpf-next/net/xfrm/xfrm_replay.c`
- Purpose: implements inbound anti-replay validation and outbound sequence allocation for XFRM states, supporting legacy, bitmap, and ESN replay modes.
- Important symbols: `xfrm_replay_check()`, `xfrm_replay_recheck()`, `xfrm_replay_advance()`, and `xfrm_replay_overflow()` are the main mode-dispatch APIs. `xfrm_replay_seqhi()` computes ESN high bits. `xfrm_init_replay()` validates replay configuration and selects `x->repl_mode`.
- Data structures/configuration: legacy mode uses `x->replay`; BMP/ESN use `x->replay_esn` and bitmap storage sized by `bmp_len`. ESN requires `XFRM_STATE_ESN`; offload builds change overflow accounting under `CONFIG_XFRM_OFFLOAD`.
- Dependencies/integration: uses `struct xfrm_state` replay fields, `XFRM_SKB_CB` sequence metadata, audit helpers (`xfrm_audit_state_replay*`), KM async event notifications (`km_state_notify` via `xfrm_replay_notify*`), timers (`x->rtimer`), and device ESN sync (`xfrm_dev_state_advance_esn`).
- Integration role: this is the sequence-window correctness layer between packet processing and SA state. Input paths call check/recheck/advance; output paths call overflow helpers to allocate per-packet or per-GSO sequence numbers.
- Risks: ESN wrap and bitmap index math are subtle; mistakes would accept replays or drop valid packets. Notify logic assumes the state lock is held. Offload and GSO paths must keep software and hardware-visible sequence state aligned, especially around wrap.
- Study notes: compare the three mode families side by side. The difference between `check` and `recheck` matters mainly for ESN, where cached high-bit interpretation can go stale.

## `sources/bpf-next/net/xfrm/xfrm_state.c`
- Purpose: core SAD implementation for XFRM states/SAs. It manages state lifecycles, hashing, acquisition, update/delete/flush, KM interaction, replay timer hookup, AF/type registration, migration, and state lookup for both input and outbound policy resolution.
- Important symbols:
  `xfrm_state_find()` is the outbound resolver used by policy/template code.
  `xfrm_input_state_lookup()` and `xfrm_state_lookup()` are main inbound/general lookup helpers.
  `xfrm_state_add()/xfrm_state_update()/xfrm_state_delete()/xfrm_state_flush()` manage SAD contents.
  `__xfrm_init_state()/xfrm_init_state()` bind type/mode/replay handlers.
  KM-facing hooks include `km_query()`, `km_state_notify()`, `km_policy_notify()`, `xfrm_register_km()`.
- Data structures/configuration: per-net SAD is indexed four ways (`state_bydst`, `state_bysrc`, `state_byspi`, `state_byseq`) plus per-CPU input cache. Insert ordering is special-cased so packet-offload SAs stay at list heads. Mode/type tables are dynamically registered; IPv6 sub-policy sorting logic is only built with `CONFIG_XFRM_SUB_POLICY` and IPv6.
- Dependencies/integration: tightly coupled to `net->xfrm` bookkeeping, `xfrm_hash.h`, replay logic from `xfrm_replay.c`, policy resolution in `xfrm_policy.c`, offload hooks (`xfrm_dev_*`), security hooks, audit, netlink extack messages, module autoload for type/mode/offload providers, and per-net sysctl/statistics code.
- Integration role: this file is the SA backend that policy lookup ultimately consumes. It also mediates between kernel packet paths and user/KM control planes by creating ACQ placeholders, emitting acquire/expire/report/migrate notifications, and resolving registered transform types/modes.
- Risks: state lifetime is concurrency-heavy: RCU plus multiple hash tables plus GC workqueues plus timer callbacks. ACQ placeholder replacement and CPU-specific acquire paths are easy to get wrong. Hash resize uses seqcount/RCU and must preserve special ordering. Offload teardown has separate GC handling, so device refs and list membership are sensitive.
- Study notes: start with `xfrm_state_find()` and `xfrm_state_add()` to understand normal SA resolution and installation. Then read `__xfrm_init_state()` for mode/type binding, and `km_query()/xfrm_register_km()` for control-plane coupling.

## `sources/bpf-next/net/xfrm/xfrm_state_bpf.c`
- Purpose: exposes unstable BPF kfuncs for XDP programs to look up and release `struct xfrm_state`.
- Important symbols: `struct bpf_xfrm_state_opts` defines the ABI-like options block; `bpf_xdp_get_xfrm_state()` performs validated lookup; `bpf_xdp_xfrm_state_release()` drops the acquired ref; `register_xfrm_state_bpf()` registers the kfunc set for `BPF_PROG_TYPE_XDP`.
- Dependencies/configuration: depends on BTF/kfunc registration, XDP context layout (`xdp_md`/`xdp_buff`), network-namespace lookup by ID, and `xfrm_state_lookup()` from the SAD code.
- Integration role: narrow observability/control hook from XDP BPF into XFRM state objects. The verifier-enforced acquire/release contract maps directly onto XFRM refcounting.
- Risks: interface is explicitly unstable, so callers cannot rely on long-term compatibility. `opts__sz` must exactly match `BPF_XFRM_STATE_OPTS_SZ`; netns lookup must pair `get_net_ns_by_id()` with `put_net()`. Only lookup errors are surfaced through `opts->error`.
- Study notes: this is not a general BPF XFRM API, just a low-level XDP-only state lookup/release pair.

## `sources/bpf-next/net/xfrm/xfrm_sysctl.c`
- Purpose: initializes and registers per-net XFRM sysctls.
- Important symbols: `__xfrm_sysctl_init()` sets defaults; `xfrm_sysctl_init()` duplicates the table, binds per-net storage, and registers under `net/core`; `xfrm_sysctl_fini()` unregisters and frees the copied table.
- Important configuration: exported knobs are `xfrm_aevent_etime`, `xfrm_aevent_rseqth`, `xfrm_larval_drop`, and `xfrm_acq_expires`. Non-initial user namespaces get `table_size = 0`, effectively hiding the sysctls from unprivileged containers while still initializing backing values.
- Dependencies/integration: values feed replay/AE notification timing, larval-SA behavior, and acquire expiration handling in the broader XFRM state/policy code.
- Risks: teardown assumes `net->xfrm.sysctl_hdr` is valid in the registered path. Visibility restriction via `table_size = 0` is intentional but subtle; the sysctl backing values still exist even when no entries are exposed.
- Study notes: use this file to map runtime tunables back to behavior in `xfrm_policy.c` and `xfrm_state.c`, especially `sysctl_larval_drop` and `sysctl_acq_expires`.
