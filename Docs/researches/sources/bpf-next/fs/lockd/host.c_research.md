# Research: sources/bpf-next/fs/lockd/host.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/host.c`
- Purpose: shared client/server host-cache management for NLM peers, including RPC client binding, GC, and reboot tracking.
- Important symbols: `struct nlm_lookup_host_info`; hash helpers for IPv4/IPv6 addresses; `nlm_alloc_host()` / `nlm_destroy_host_locked()`; `nlmclnt_lookup_host()` and `nlmsvc_lookup_host()`; `nlmclnt_release_host()` / `nlmsvc_release_host()`; `nlm_bind_host()` and `nlm_rebind_host()`; `nlm_host_rebooted()`; shutdown and GC helpers.
- Dependencies/configuration: depends on netns state in `struct lockd_net`, NSM handle cache from `mon.c`, SunRPC client creation flags, and NLM version tables from `clntxdr.c`.
- Integration role: this is the shared identity/cache layer for remote peers, ensuring lock state, NSM tracking, and RPC transport reuse are all keyed consistently by address/protocol/version/netns.
- Risks: lifetimes are split across refcounts plus mark-and-sweep GC; server and client host tables have different release semantics; UDP peers need periodic `rpc_force_rebind`; shutdown must synchronize with ongoing async RPC users.
- Study notes: understand the distinction between `h_state` and `h_nsmstate`; `nlmclnt_shutdown_rpc_clnt()` exists specifically to cancel outstanding client tasks without racing host destruction.
