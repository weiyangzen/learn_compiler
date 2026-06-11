## `sources/bpf-next/net/netfilter/ipvs/ip_vs_core.c`
Purpose: IPVS data-plane core. It owns packet scheduling, connection creation, NAT/ICMP mangling, Netfilter hook entrypoints, resizable hash-table helpers, and per-netns/module lifecycle.

Important symbols/configuration:
- `ip_vs_schedule()` and `ip_vs_sched_persist()` create `ip_vs_conn` entries for normal and persistent services.
- `ip_vs_leave()` decides bypass vs ICMP unreachable when a service exists but no destination is usable.
- `ip_vs_in_hook()` and `ip_vs_out_hook()` are the main ingress/egress Netfilter hooks; `ip_vs_forward_icmp()` catches forwarded ICMP for fwmark cases.
- `ip_vs_rht_*` helpers implement RCU-friendly resizable hash tables with seqcounts, bucket bit-locks, load-factor thresholds, and two-table transitions during resize.
- `ip_vs_nat_icmp()` / `_v6()`, `ip_vs_in_icmp()` / `_v6()`, `ip_vs_out_icmp()` / `_v6()` handle related ICMP/ICMPv6 translation.
- Hook registration is split by AF in `ip_vs_ops4[]` / `ip_vs_ops6[]`; IPv6 paths are heavily `#ifdef CONFIG_IP_VS_IPV6`.

Dependencies and integration:
- Depends on protocol callbacks from `struct ip_vs_protocol` (`conn_in_get`, `conn_out_get`, `state_transition`, `snat_handler`, `conn_schedule`).
- Uses service/scheduler/destination objects managed by control-plane code and connection objects from the connection layer.
- Integrates with Netfilter, routing (`ip_route_me_harder`, `ip6_route_me_harder`), defragmentation, conntrack/notrack, and per-CPU stats.
- Exports core symbols for schedulers/protocol helpers and registers per-netns state plus module init/exit.

Risks:
- Concurrency is subtle: RCU + seqcount + bucket locks + resizer transitions can cause reader retries and duplicate observations for walkers.
- Many paths mutate skb contents after fragment handling and `skb_ensure_writable()`: easy area for checksum or header-offset bugs.
- ICMP/tunnel handling has several protocol-specific branches; wrong embedded-header interpretation would misroute error traffic.
- `ip_vs_proto_name()` uses a static buffer for unknown protocols, so callers must not assume thread-safe stable storage.

Study notes:
- Trace `ip_vs_in_hook()` first; it shows the full request path: existing conn lookup, reuse/reschedule logic, scheduling, stats, state update, transmit.
- Then follow `ip_vs_out_hook()` for reply SNAT and real-server-initiated UDP handling.
- The `*ignored` contract in `ip_vs_schedule()` is important for understanding when callers should accept, drop, or emit ICMP.

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_ctl.c`
Purpose: IPVS control plane. It manages services and destinations, service hash tables and resizing, sysctls/procfs, sockopt and Generic Netlink APIs, notifier cleanup, and per-netns control initialization.

Important symbols/configuration:
- Service-table core: `ip_vs_svc_hash()`, `ip_vs_svc_unhash()`, `ip_vs_service_find()`, `svc_resize_work_handler()`.
- Destination management: `ip_vs_add_dest()`, `ip_vs_edit_dest()`, `ip_vs_del_dest()`, `ip_vs_lookup_dest()`, `ip_vs_find_real_service()`, `ip_vs_find_tunnel()`.
- Service lifecycle: `ip_vs_add_service()`, `ip_vs_edit_service()`, `ip_vs_del_service()`, `ip_vs_flush()`.
- Destination trash keeps removed dests alive while connections still reference them: `ip_vs_trash_put_dest()`, `ip_vs_trash_get_dest()`, `ip_vs_dest_trash_expire()`.
- Stats/export helpers: `ip_vs_copy_stats()`, `ip_vs_zero_stats()`, procfs show functions, sockopt getters, Generic Netlink dump/fill routines.
- Sysctl table `vs_vars[]` exposes runtime tuning such as `conn_lfactor`, `svc_lfactor`, `backup_only`, `schedule_icmp`, `nat_icmp_send`, estimator settings, and sync-daemon parameters.

Dependencies and integration:
- Calls back into core for hook registration/unregistration and uses the estimator subsystem for service/dest/total counters.
- Uses scheduler modules and persistence engines by name, and manages their module refs through bind/unbind helpers.
- Integrates with procfs, sysctl, legacy sockopt ABI, Generic Netlink ABI, and netdevice notifier cleanup for cached routes.
- Service table behavior mirrors the resizable-hash design in core; connection-table sizing is also triggered here during first-service creation.

Risks:
- Locking is dense: `service_mutex`, `svc_resize_sem`, RCU, seqcounts, bucket locks, per-dest locks, and trash locks all interact.
- ABI split is real: old sockopt paths are IPv4-centric and cannot expose heterogeneous AF destination pools.
- Mixed-family destinations are allowed only in constrained cases and explicitly block sync-daemon setup.
- Trash/refcount lifecycle is easy to get wrong conceptually; deleted destinations may persist for active connections and later be reattached.

Study notes:
- Read service lookup/resizing together; they explain most control-plane scalability decisions.
- Compare sockopt and Generic Netlink handlers to see how old IPv4-only ABI maps to the newer nested-attribute interface.
- The control-plane cleanup path is staged: flush services first, then trash/sysctl/procfs/estimator teardown.

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_dh.c`
Purpose: Scheduler module implementing destination hashing: map request destination IP to a fixed bucket and pick the corresponding real server.

Important symbols/configuration:
- `struct ip_vs_dh_state` holds a fixed `IP_VS_DH_TAB_SIZE` bucket array; default size is `1 << CONFIG_IP_VS_DH_TAB_BITS`, with fallback 256 buckets.
- `ip_vs_dh_hashkey()` folds IPv4/IPv6 address material into a bucket index.
- `ip_vs_dh_reassign()` repopulates all buckets whenever the destination set changes.
- `ip_vs_dh_schedule()` performs the actual lookup and rejects unavailable, zero-weight, or overloaded destinations.
- Scheduler registration is via `ip_vs_dh_scheduler` with `init_service`, `done_service`, `add_dest`, `del_dest`, and `schedule`.

Dependencies and integration:
- Depends on generic scheduler registration APIs from IPVS core.
- Uses service destination list ordering to assign buckets; no independent balancing metadata exists beyond that list.
- Holds destination references per bucket with RCU publication and explicit `ip_vs_dest_hold()` / `ip_vs_dest_put()`.

Risks:
- Bucket assignment is simple round-robin over the current destination list, not consistent hashing with minimal remap guarantees.
- Every destination change triggers full bucket-table reassignment.
- Behavior depends on destination list order; admin changes may remap large parts of traffic.

Study notes:
- This scheduler is intentionally small; the meaningful behavior is in `ip_vs_dh_reassign()` and the availability checks in `ip_vs_dh_schedule()`.
- Pair it mentally with `cache_bypass` from core comments: if the chosen cache node is dead or overloaded, bypass behavior matters.

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_est.c`
Purpose: Per-netns estimator subsystem for IPVS statistics. It converts per-CPU packet/byte/connection counters into smoothed rates using dedicated kthreads.

Important symbols/configuration:
- `ip_vs_chain_estimation()` sums per-CPU counters and updates EWMA-like fields in `struct ip_vs_estimator`.
- `ip_vs_estimation_kthread()` runs periodic estimation on assigned chains/ticks.
- `ip_vs_start_estimator()` and `ip_vs_stop_estimator()` attach/detach `ip_vs_stats` objects from the estimator machinery.
- `ip_vs_est_reload_start()`, `ip_vs_est_kthread_start()`, `ip_vs_est_kthread_stop()`, and `est_reload_work_handler()` handle kthread config reloads.
- `ip_vs_est_calc_phase()` benchmarks and computes `est_chain_max`, then redistributes estimators across kthreads/chains.
- `ip_vs_zero_estimator()` and `ip_vs_read_estimator()` reset/decode rate values.

Dependencies and integration:
- Consumes per-CPU counters written in softirq paths by core/service/dest logic.
- Controlled through `netns_ipvs` fields and sysctls set in control code (`run_estimation`, cpulist, nice, thread limits).
- Total, service, and destination stats all use this same machinery.

Risks:
- Coordination spans `service_mutex`, `est_mutex`, RCU, delayed work, and kthread stop/start events.
- Estimators can temporarily live in `est_temp_list` before full placement, so startup/reload timing affects when rates become meaningful.
- The calculation phase intentionally tears down and redistributes estimator chains; reasoning about lifetime requires care.

Study notes:
- Start with the header comments; they explain the architecture better than the code alone.
- The key mental model is: producers update per-CPU counters cheaply, estimator threads periodically fold them into aggregate/rate snapshots.
- `ip_vs_est_calc_phase()` is the unusual part; it autotunes work-per-chain rather than using a fixed constant.

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_fo.c`
Purpose: Very small weighted failover scheduler. It always chooses the highest-weight non-overloaded destination.

Important symbols/configuration:
- `ip_vs_fo_schedule()` scans `svc->destinations`, tracking the highest `weight`.
- It ignores overloaded destinations via `IP_VS_DEST_F_OVERLOAD`.
- Registration is through `ip_vs_fo_scheduler`, which only supplies `.schedule`.

Dependencies and integration:
- Uses generic scheduler registration from IPVS core.
- Reads destination flags, weights, and connection counters maintained elsewhere; it does not keep private state.

Risks:
- No load spreading: all eligible traffic goes to the single highest-weight destination until it is overloaded or its weight changes.
- Availability filtering is weaker than some other schedulers: it keys on overload and positive weight, not explicit richer placement logic.

Study notes:
- This is a policy module, not infrastructure. Nearly all behavior is visible in one loop.
- Compare it with `ip_vs_dh.c` to distinguish stateful schedulers from stateless “pick best current target” policies.

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_ftp.c`
Purpose: IPVS application helper for FTP control/data coordination. It parses FTP control commands/responses, creates related IPVS connection entries for data channels, and uses conntrack/NAT helpers to rewrite passive-mode responses.

Important symbols/configuration:
- Module parameter `ports[]` controls which FTP control ports are monitored; default includes 21.
- `ip_vs_ftp_in()` parses client-side `PORT`, `EPRT`, `PASV`, and `EPSV` commands.
- `ip_vs_ftp_out()` parses server passive-mode replies (`227`, `229`), creates/updates related data-channel connections, and rewrites payload via `nf_nat_mangle_tcp_packet()`.
- `ip_vs_ftp_get_addrport()` is the key parser for both classic and extended FTP address/port syntax.
- `ip_vs_ftp_init_conn()` marks control connections with `IP_VS_CONN_F_NFCT`, requiring conntrack/NAT integration.

Dependencies and integration:
- Depends on TCP/IP header parsing from IPVS core, conntrack/NAT expectation helpers, and IPVS app registration APIs.
- Creates secondary `ip_vs_conn` entries and attaches them to the control connection with `ip_vs_control_add()`.
- Registered per-netns via `ip_vs_ftp_ops`; actual helper instance is registered through `register_ip_vs_app()` plus per-port inclusions.

Risks:
- FTP parsing is payload-sensitive and assumes writable linear skb data after `skb_ensure_writable()`.
- Mangling failure under memory pressure drops the packet path that needed rewriting.
- The helper is stateful through `cp->app_data`; incorrect command/response sequencing could desynchronize passive-vs-active mode handling.
- It only unregisters the app on netns exit when `exiting_module` is set, so runtime module/netns teardown ordering matters.

Study notes:
- Focus on how control-plane text commands are converted into IPVS connection templates for future data channels.
- `ip_vs_ftp_out()` is the most integration-heavy path because it combines parsing, connection creation, NAT payload rewrite, and conntrack expectation setup.
- Extended FTP support (`EPRT`/`EPSV`) is present and AF-aware; classic `PORT`/`PASV` handling is IPv4-specific.
