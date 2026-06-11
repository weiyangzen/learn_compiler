## `sources/bpf-next/net/ipv4/tcp_bic.c`
- Purpose: legacy BIC TCP congestion-control module. It behaves like Reno for small windows, then uses BIC’s binary-search/linear growth logic for large `snd_cwnd`.
- Important symbols/config: module params `fast_convergence`, `max_increment`, `low_window`, `beta`, `initial_ssthresh`, `smooth_part`; per-socket state in `struct bictcp` (`cnt`, `last_max_cwnd`, `epoch_start`, delayed-ACK estimate).
- Core logic: `bictcp_update()` derives `cnt` = ACKs per cwnd increment from current cwnd vs `last_max_cwnd`; `bictcp_cong_avoid()` uses `tcp_slow_start()` then `tcp_cong_avoid_ai()`; `bictcp_recalc_ssthresh()` applies beta backoff and fast convergence.
- Dependencies/integration: plugs into `tcp_congestion_ops`; relies on helpers from `net/tcp.h` (`tcp_is_cwnd_limited`, `tcp_snd_cwnd`, `tcp_reno_undo_cwnd`, `ack_sample`, `tcp_register_congestion_control`).
- Risks: arithmetic is parameter-sensitive; delayed-ACK compensation rewrites `cnt` and must never hit zero; behavior depends on jiffy-granularity caching in `bictcp_update()`.
- Study notes: compare directly with `tcp_cubic.c`; this file is the simpler predecessor and shares naming/shape (`struct bictcp`, fast-convergence path, beta scaling).

## `sources/bpf-next/net/ipv4/tcp_bpf.c`
- Purpose: installs BPF-aware TCP send/receive/proto overrides for `sk_msg`, sockmap/sockhash redirection, ingress queuing, and optional stream-parser based receive paths.
- Important symbols/config: `tcp_bpf_sendmsg_redir()`, `tcp_bpf_push()`, `bpf_tcp_ingress()`, `tcp_bpf_recvmsg[_parser]()`, `tcp_bpf_send_verdict()`, `tcp_bpf_update_proto()`, `tcp_bpf_clone()`. Proto variants are stored in `tcp_bpf_prots[ipv4/ipv6][BASE/TX/RX/TXRX]`.
- Core logic: send path copies userspace data into `sk_msg`, runs psock verdict (`PASS`, `REDIRECT`, `DROP`), then either transmits with `tcp_sendmsg_locked()` using `MSG_SPLICE_PAGES` or redirects; receive path can read from psock ingress messages or fall back to normal `tcp_recvmsg`.
- Dependencies/integration: depends on `sk_psock`, `sk_msg`, TLS TX ULP (`tls_sw_has_ctx_tx()`), stream parser support, socket proto replacement via `sock_replace_proto()`, and BPF psock program hooks.
- Concurrency/integration role: careful lock/RCU/refcount handling around `sk_psock_get/put`, `lock_sock`, ingress wait queues, and temporary proto replacement. IPv6 proto templates are lazily rebuilt if base ops change.
- Risks: subtle memory accounting (`sk_mem_charge/uncharge`, `sk_rmem_alloc`), verdict state machine persistence across cork/apply-bytes, and lock dropping around redirect make this easy to regress. `tcp_bpf_assert_proto_ops()` shows assumptions about unchanged default proto callbacks.
- Study notes: this is the central TCP/BPF transport glue, not a congestion-control file. Read alongside sockmap/sk_msg helpers if expanding research.

## `sources/bpf-next/net/ipv4/tcp_cdg.c`
- Purpose: CAIA Delay-Gradient congestion control using RTT gradients rather than pure loss, with optional HyStart, shadow window, inefficacy detection, and tolerance heuristics.
- Important symbols/config: module params `window`, `backoff_beta`, `backoff_factor`, `hystart_detect`, `use_ineff`, `use_shadow`, `use_tolerance`; state in `struct cdg` tracks RTT min/max pairs, gradient ring buffer, backoff counters, shadow window, and delayed-ACK filter state.
- Core logic: `tcp_cdg_acked()` collects RTT extrema; `tcp_cdg_grad()` computes current/smoothed delay gradient; `tcp_cdg_backoff()` probabilistically enters CWR using `nexp_u32(grad * backoff_factor)`; `tcp_cdg_ssthresh()` selects backoff/shadow/tolerance reduction policy.
- Dependencies/integration: standard `tcp_congestion_ops` hooks plus CA events (`CA_EVENT_CWND_RESTART`, `CA_EVENT_COMPLETE_CWR`), `tcp_enter_cwr()`, Reno helpers for additive growth and undo, and per-socket private storage.
- Risks: behavior changes materially with sysfs/module parameters; memory allocation failure for `gradients` silently degrades to `window = 1`; probabilistic backoff and tolerance state can be hard to reason about in tests.
- Study notes: distinct from Vegas-style delay controllers because it uses RTT gradients and explicit effectual/ineffectual backoff tracking. `nexp_u32()` is a hand-rolled fixed-point negative exponential approximation worth isolating.

## `sources/bpf-next/net/ipv4/tcp_cong.c`
- Purpose: common TCP congestion-control framework: registry, default/allowed algorithm management, per-socket assignment/reinit/cleanup, and built-in Reno helpers.
- Important symbols/config: global registry `tcp_cong_list` guarded by `tcp_cong_list_lock`; lookup functions `tcp_ca_find[_autoload|_key]`; lifecycle ops `tcp_register_congestion_control()`, `tcp_unregister_congestion_control()`, `tcp_update_congestion_control()`, `tcp_set_default_congestion_control()`, `tcp_set_congestion_control()`.
- Reno implementation: exports `tcp_slow_start()`, `tcp_cong_avoid_ai()`, `tcp_reno_cong_avoid()`, `tcp_reno_ssthresh()`, `tcp_reno_undo_cwnd()`, plus global `tcp_reno` ops. These are `__bpf_kfunc` and reused by other algorithms.
- Dependencies/integration: uses RCU for list readers, module refs via `bpf_try_module_get/bpf_module_put`, netns default pointer `net->ipv4.tcp_congestion_control`, ECN setup helpers, and tracepoint `trace_tcp_cong_state_set`.
- Risks: registry keys are name-hash based (`jhash` of fixed-size name field seeded by string length); update/remove correctness depends on RCU grace periods and caller-held refs. Policy paths distinguish restricted vs non-restricted algorithms.
- Study notes: this file is the anchor for every congestion-control module in this manifest. The other algorithms mostly provide `tcp_congestion_ops` implementations consumed here.

## `sources/bpf-next/net/ipv4/tcp_cubic.c`
- Purpose: CUBIC congestion-control module with HyStart slow-start exit and BTF kfunc exposure for BPF struct_ops use.
- Important symbols/config: module params `fast_convergence`, `beta`, `initial_ssthresh`, `bic_scale`, `tcp_friendliness`, `hystart*`; precomputed globals `cube_rtt_scale`, `beta_scale`, `cube_factor`; per-flow `struct bictcp` extends BIC state with cubic origin/K, RTT tracking, and HyStart state.
- Core logic: `bictcp_update()` computes cubic target cwnd from elapsed epoch time and `cubic_root()`, then derives `cnt`; TCP-friendliness optionally caps aggressiveness against Reno-equivalent growth. `hystart_update()` uses ACK-train and delay heuristics to cut slow start early.
- Dependencies/integration: uses Reno helpers from `tcp_cong.c`, BTF registration via `register_btf_kfunc_id_set(BPF_PROG_TYPE_STRUCT_OPS, ...)`, and standard module registration through `tcp_register_congestion_control`.
- Risks: timing arithmetic mixes jiffies and usec-derived delay cushions; correctness depends on precomputed scaling factors staying aligned with parameter values; HyStart heuristics are sensitive to pacing state and ACK spacing noise.
- Study notes: contrast with `tcp_bic.c`: same ancestry, but CUBIC adds cubic-time growth, HyStart, BPF kfunc export, and richer RTT/epoch tracking.

## `sources/bpf-next/net/ipv4/tcp_dctcp.c`
- Purpose: DCTCP implementation over Reno, using ECN marking fraction (`alpha`) and PLB state to reduce cwnd proportionally to congestion extent rather than halving blindly.
- Important symbols/config: `struct dctcp` tracks delivery counters, `dctcp_alpha`, CE state, saved loss cwnd, and `tcp_plb_state`; params `dctcp_shift_g` (bounded 0..10 via custom param ops) and `dctcp_alpha_on_init`.
- Core logic: `dctcp_init()` requires ECN-capable mode or falls back to `dctcp_reno`; `dctcp_update_alpha()` computes per-RTT CE fraction from `delivered`/`delivered_ce`, updates PLB, then applies EWMA `alpha = (1-g)*alpha + g*F`; `dctcp_ssthresh()` reduces cwnd by `alpha/2048`.
- Dependencies/integration: depends on `tcp_dctcp.h` for ECE/CWR ACK-state handling, uses Reno congestion avoidance, inet diag export via `get_info`, and BTF kfunc registration for struct_ops.
- Risks: semantics rely on delivered counters advancing at RTT boundaries (`next_seq`); fallback to Reno mutates `icsk_ca_ops` during init; concurrency note around `WRITE_ONCE(ca->dctcp_alpha)` indicates lockless reads via diagnostics.
- Study notes: DCTCP here is explicitly ECN-gated (`TCP_CONG_NEEDS_ECN`). The paired `dctcp_reno` ops keep observability (`get_info`) even when ECN is unavailable.

## `sources/bpf-next/net/ipv4/tcp_dctcp.h`
- Purpose: tiny inline helper header for DCTCP receiver-side CE/ECE/CWR ACK state handling.
- Important symbols: `dctcp_ece_ack_cwr()` toggles `TCP_ECN_DEMAND_CWR`; `dctcp_ece_ack_update()` implements a 2-state CE machine and forces immediate ACKs when CE state flips.
- Dependencies/integration: touches `tcp_sock->ecn_flags`, `inet_csk(sk)->icsk_ack.pending`, and calls `__tcp_send_ack()`. Used from `dctcp_cwnd_event()` in `tcp_dctcp.c`.
- Risks: intentionally manipulates delayed-ACK behavior; correctness depends on `prior_rcv_nxt` being maintained by caller and on event ordering between `CA_EVENT_ECN_IS_CE` / `CA_EVENT_ECN_NO_CE`.
- Study notes: despite being small, this header is protocol-significant: it translates receiver CE transitions into immediate ACK/CWR behavior.

## `sources/bpf-next/net/ipv4/tcp_diag.c`
- Purpose: TCP `SOCK_DIAG`/`inet_diag` handler for dumping, querying, and optionally destroying TCP sockets over netlink.
- Important symbols/config: handler `tcp_diag_handler`; info helpers `tcp_diag_get_info()`, `tcp_diag_get_aux()`, `tcp_diag_get_aux_size()`; dump walkers `tcp_diag_dump()`, `tcp_diag_dump_one()`, and lookup `tcp_diag_find_one_icsk()`.
- Core logic: emits `inet_diag_msg` for listening, bound-inactive, established, time-wait, and request sockets. Supports auxiliary attrs for `tcp_info`, meminfo, congestion-control info, MD5SIG keys (admin-only), and active ULP metadata.
- Dependencies/integration: uses inet hash tables (`lhash2`, `bhash2`, `ehash`), `inet_sk_diag_fill()`, `sock_diag_check_cookie()`, optional `CONFIG_TCP_MD5SIG` and `CONFIG_INET_DIAG_DESTROY`, and netlink capability checks.
- Concurrency/risks: bucket walking is chunked (`SKARR_SZ=16`) to avoid long BH-disabled sections; heavy use of refcount/RCU/lock discipline. ABI layout assumptions are guarded by `BUILD_BUG_ON` for request/timewait socket field offsets.
- Study notes: this file is largely monitoring/ABI plumbing. The aux-size calculation mirrors emitted attributes and is critical for avoiding `-EMSGSIZE`.

## `sources/bpf-next/net/ipv4/tcp_fastopen.c`
- Purpose: TCP Fast Open implementation support: request-socket lifetime management, cookie key/context handling, passive/active Fast Open decision logic, and active blackhole mitigation.
- Important symbols/config: request handling via `reqsk_fastopen_remove()`; key/context routines `tcp_fastopen_init_key_once()`, `tcp_fastopen_reset_cipher()`, `tcp_fastopen_get_cipher()`, cookie generation/check helpers; passive path `tcp_try_fastopen()`; active path `tcp_fastopen_cookie_check()`, `tcp_fastopen_defer_connect()`, and blackhole controls.
- Core logic: passive side validates/generates SipHash-based cookies from src/dst addresses, optionally creates a child socket before 3WHS completes (`tcp_fastopen_create_child()`), and queues SYN payload/FIN via `tcp_fastopen_add_skb()`. Active side can defer SYN until first write if a cookie is usable.
- Dependencies/integration: ties into listener `fastopen_queue`, request sockets, RCU-published `tcp_fastopen_context`, per-net sysctls (`sysctl_tcp_fastopen`, blackhole timeout), TCP stats, dst metrics, and retransmission timers.
- Concurrency/risks: request lifetime is delicate because child sockets can reference `request_sock` pre-accept; dedicated `fastopenq->lock` protects queue membership and `tfo_listener`. Context/key updates rely on RCU/xchg publishing. Blackhole detection uses ordered stamp/counter memory barriers.
- Study notes: this file is more state-management than cryptography; cookie generation is simple SipHash over address tuples, but the tricky parts are queue/accounting and handshake edge cases.

## `sources/bpf-next/net/ipv4/tcp_highspeed.c`
- Purpose: RFC 3649 HighSpeed TCP congestion-control module using table-driven AIMD parameters for very large windows.
- Important symbols/config: static `hstcp_aimd_vals[]` maps cwnd thresholds to multiplicative-decrease factors (`md`); `struct hstcp` stores current AIMD table index `ai`.
- Core logic: `hstcp_cong_avoid()` behaves like slow start first, then adjusts `ai` so `snd_cwnd` stays within the proper threshold band and grows roughly by `a(w)/w`; `hstcp_ssthresh()` applies table-selected multiplicative decrease.
- Dependencies/integration: standard `tcp_congestion_ops` with Reno undo helper; registration guarded by `BUILD_BUG_ON(sizeof(struct hstcp) > ICSK_CA_PRIV_SIZE)`.
- Risks: cwnd clamp is reduced in `hstcp_init()` to keep MD arithmetic safe (`0xffffffff/128`); table boundaries and while-loop adjustment mean abrupt parameter shifts as cwnd crosses thresholds.
- Study notes: simpler than many others here: the algorithm is almost entirely encoded in the static AIMD table plus one index.

## `sources/bpf-next/net/ipv4/tcp_htcp.c`
- Purpose: H-TCP congestion-control module for high-speed/long-distance links, adapting both additive increase (`alpha`) and multiplicative decrease (`beta`) using elapsed time since congestion, RTT, and optional throughput-based mode switching.
- Important symbols/config: module params `use_rtt_scaling`, `use_bandwidth_switch`; `struct htcp` stores alpha/beta, RTT extrema, bandwidth estimates, congestion timestamps, and undo snapshots.
- Core logic: `measure_achieved_throughput()` updates RTT/bandwidth estimates from ACK samples; `htcp_beta_update()` and `htcp_alpha_update()` compute current parameters; `htcp_recalc_ssthresh()` applies beta on congestion; `htcp_cong_avoid()` increases cwnd based on alpha-scaled credits.
- Dependencies/integration: uses TCP CA state transitions in `htcp_state()`, ACK sampling via `.pkts_acked`, Reno undo helper, jiffies-based timing, and per-socket private state.
- Risks: bandwidth-switch heuristic can abruptly reset to conservative beta if achieved bandwidth changes too much; undo path restores multiple historical fields and must stay aligned with state transitions.
- Study notes: a useful contrast with Illinois/CDG: H-TCP adapts from time-since-congestion and throughput estimates rather than explicit delay gradients.

## `sources/bpf-next/net/ipv4/tcp_hybla.c`
- Purpose: TCP Hybla module designed to compensate long-RTT paths by scaling growth with `rho = RTT / RTT0`.
- Important symbols/config: module param `rtt0` (reference RTT in ms); `struct hybla` stores scaled `rho`, `rho^2`, a fractional cwnd accumulator `snd_cwnd_cents`, enable flag, and minimum RTT seen.
- Core logic: `hybla_recalc_param()` derives fixed-point rho terms from `srtt_us`; `hybla_cong_avoid()` uses exponential-style growth in slow start (`2^rho - 1`, approximated via `hybla_fraction()`) and `rho^2 / cwnd` in congestion avoidance, accumulating sub-packet increments.
- Dependencies/integration: falls back to Reno if disabled by state, reuses Reno ssthresh/undo, and directly manipulates `snd_cwnd`, `snd_cwnd_cnt`, and clamp.
- Risks: initialization forces `snd_cwnd = 2` then replaces it with `rho`; growth depends on fixed-point approximations and caps `rho`’s integer component in slow start (`min(ca->rho, 16U)`), so extreme RTT ratios are intentionally curtailed.
- Study notes: this file is self-contained and arithmetic-heavy; the key idea is fairness compensation for long RTT rather than queue/delay adaptation.

## `sources/bpf-next/net/ipv4/tcp_illinois.c`
- Purpose: TCP Illinois congestion-control module combining loss and queuing delay, adapting additive increase (`alpha`) and multiplicative decrease (`beta`) from RTT statistics.
- Important symbols/config: module params `win_thresh` and `theta`; `struct illinois` tracks RTT sums/counts, base/max RTT, RTT-round boundary `end_seq`, current alpha/beta, ACKed packets, and low-delay hysteresis flags.
- Core logic: `tcp_illinois_acked()` records RTT samples per round; `update_params()` recalculates alpha/beta once per RTT using `avg_delay()` and `max_delay()`; `tcp_illinois_cong_avoid()` applies slow start or alpha-scaled increase; `tcp_illinois_ssthresh()` reduces by beta-scaled decrement.
- Dependencies/integration: exposes Vegas-format diagnostics through `.get_info`, reuses Reno undo, uses ACK sampling and `snd_nxt` boundaries to define RTT rounds.
- Risks: delay math is bounded by `RTT_MAX` to avoid overflow; parameter adaptation only occurs when enough RTT samples exist; `ca->acked` is consumed/reset across ACK processing, so changes to callback ordering would matter.
- Study notes: Illinois sits between pure loss and pure delay schemes. Its diagnostic export via `INET_DIAG_VEGASINFO` reflects reuse of an existing netlink structure rather than algorithm identity.
