# Research: sources/bpf-next/net/ipv4/tcp_dctcp.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_dctcp.c`
- Purpose: DCTCP implementation over Reno, using ECN marking fraction (`alpha`) and PLB state to reduce cwnd proportionally to congestion extent rather than halving blindly.
- Important symbols/config: `struct dctcp` tracks delivery counters, `dctcp_alpha`, CE state, saved loss cwnd, and `tcp_plb_state`; params `dctcp_shift_g` (bounded 0..10 via custom param ops) and `dctcp_alpha_on_init`.
- Core logic: `dctcp_init()` requires ECN-capable mode or falls back to `dctcp_reno`; `dctcp_update_alpha()` computes per-RTT CE fraction from `delivered`/`delivered_ce`, updates PLB, then applies EWMA `alpha = (1-g)*alpha + g*F`; `dctcp_ssthresh()` reduces cwnd by `alpha/2048`.
- Dependencies/integration: depends on `tcp_dctcp.h` for ECE/CWR ACK-state handling, uses Reno congestion avoidance, inet diag export via `get_info`, and BTF kfunc registration for struct_ops.
- Risks: semantics rely on delivered counters advancing at RTT boundaries (`next_seq`); fallback to Reno mutates `icsk_ca_ops` during init; concurrency note around `WRITE_ONCE(ca->dctcp_alpha)` indicates lockless reads via diagnostics.
- Study notes: DCTCP here is explicitly ECN-gated (`TCP_CONG_NEEDS_ECN`). The paired `dctcp_reno` ops keep observability (`get_info`) even when ECN is unavailable.
