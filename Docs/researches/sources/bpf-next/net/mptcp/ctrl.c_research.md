# Research: sources/bpf-next/net/mptcp/ctrl.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/ctrl.c`
- Purpose: per-network-namespace MPTCP control plane state, sysctl registration, feature toggles, scheduler/path-manager selection, and active-side blackhole fallback policy.
- Important symbols/config: `struct mptcp_pernet` stores enable bits, timeouts, checksum mode, PM/scheduler names, and blackhole state; sysctls under `net/mptcp` include `enabled`, `checksum_enabled`, `pm_type`, `scheduler`, `path_manager`, `blackhole_timeout`, `syn_retrans_before_tcp_fallback`, and others.
- Blackhole logic: `mptcp_active_disable()` increments exponential backoff state; `mptcp_active_should_disable()` computes disable windows capped at `2^6 * blackhole_timeout`; `mptcp_active_enable()` resets after successful non-loopback connection.
- Dependencies: sysctl APIs, pernet registration, scheduler/PM registries, and MIB counters.
- Integration role: central policy/config entry point consumed by option emission, PM selection, and connection fallback decisions.
- Risks/study notes: sysctl setters validate names by lookup under RCU, not by storing refs; `pm_type` and `path_manager` are kept in sync manually; blackhole state uses explicit memory barriers and is subtle concurrency-wise.
