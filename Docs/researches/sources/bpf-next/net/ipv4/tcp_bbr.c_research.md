# Research: sources/bpf-next/net/ipv4/tcp_bbr.c

Source group: `group-004070-028c0a44359d`
Grouped report: `Docs/researches/groups/group-004070-028c0a44359d_research.md`

## `sources/bpf-next/net/ipv4/tcp_bbr.c`
- Purpose: the BBR congestion-control module. It models bottleneck bandwidth and minimum RTT, then derives pacing rate and cwnd from that model instead of reacting directly to loss in Reno/CUBIC style.
- Important symbols/configuration: state enum `bbr_mode`; per-connection control block `struct bbr`; core model updates (`bbr_update_bw()`, `bbr_update_min_rtt()`, `bbr_update_ack_aggregation()`, `bbr_check_full_bw_reached()`, `bbr_check_drain()`); control outputs (`bbr_set_pacing_rate()`, `bbr_set_cwnd()`); main callback set (`bbr_init()`, `bbr_main()`, `bbr_ssthresh()`, `bbr_undo_cwnd()`, `bbr_set_state()`). Constants encode the gain cycle, startup/drain behavior, policer heuristics, and probe-rtt timing.
- Dependencies: uses TCP delivery-rate accounting, pacing fields, RTT/loss samples (`rate_sample`), `minmax` filtering, inet diag info export, module registration, and BTF/BPF struct-ops exposure via `BTF_KFUNCS`.
- Integration role: this is a pluggable `tcp_congestion_ops` implementation registered with the TCP core. The core TCP stack supplies ACK/loss/rate samples; BBR returns pacing/cwnd policy and exposes optional diagnostic info (`bbr_get_info()`).
- Risks: algorithm behavior depends on precise timestamp/delivery accounting and on heuristics around app-limited traffic, ACK aggregation, and policer detection. The code explicitly manages overflow/rounding in bandwidth conversions and uses packed bitfields heavily, so silent arithmetic or layout mistakes would be hard to debug.
- ABI/binary/tooling relevance: BBR publishes info through `INET_DIAG_BBRINFO` and exports several callbacks as BPF struct-ops kfuncs, so its function signatures and state semantics matter beyond the module itself.
- Study notes: read in this order: `struct bbr` fields, mode constants, `bbr_update_model()`, `bbr_main()`, then mode-transition helpers (`bbr_check_drain()`, `bbr_update_min_rtt()`, `bbr_reset_probe_bw_mode()`). That makes the Startup -> Drain -> ProbeBW -> ProbeRTT loop much easier to follow.
