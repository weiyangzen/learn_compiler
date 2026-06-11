# Research: sources/bpf-next/net/ipv4/tcp_cubic.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_cubic.c`
- Purpose: CUBIC congestion-control module with HyStart slow-start exit and BTF kfunc exposure for BPF struct_ops use.
- Important symbols/config: module params `fast_convergence`, `beta`, `initial_ssthresh`, `bic_scale`, `tcp_friendliness`, `hystart*`; precomputed globals `cube_rtt_scale`, `beta_scale`, `cube_factor`; per-flow `struct bictcp` extends BIC state with cubic origin/K, RTT tracking, and HyStart state.
- Core logic: `bictcp_update()` computes cubic target cwnd from elapsed epoch time and `cubic_root()`, then derives `cnt`; TCP-friendliness optionally caps aggressiveness against Reno-equivalent growth. `hystart_update()` uses ACK-train and delay heuristics to cut slow start early.
- Dependencies/integration: uses Reno helpers from `tcp_cong.c`, BTF registration via `register_btf_kfunc_id_set(BPF_PROG_TYPE_STRUCT_OPS, ...)`, and standard module registration through `tcp_register_congestion_control`.
- Risks: timing arithmetic mixes jiffies and usec-derived delay cushions; correctness depends on precomputed scaling factors staying aligned with parameter values; HyStart heuristics are sensitive to pacing state and ACK spacing noise.
- Study notes: contrast with `tcp_bic.c`: same ancestry, but CUBIC adds cubic-time growth, HyStart, BPF kfunc export, and richer RTT/epoch tracking.
