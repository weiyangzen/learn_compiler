# Research: sources/bpf-next/net/mptcp/pm.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/pm.c`
- Purpose: common path-manager runtime logic shared by kernel and userspace PMs: address comparison, ADD_ADDR retransmission tracking, signal scheduling, PM work dispatch, subflow lifecycle hooks, and PM registry.
- Important symbols/config: global PM registry `mptcp_pm_list`; per-connection ADD_ADDR retry entries `struct mptcp_pm_add_entry`; timer logic retries up to `ADD_ADDR_RETRANS_MAX`; helper predicates manage address-family compatibility, equality, and local/remote address extraction.
- Integration role: sits between option signaling (`options.c`), per-connection PM state in `mptcp_sock`, and specific PM backends such as kernel PM or userspace PM.
- Event/work flow: functions like `mptcp_pm_fully_established()`, `mptcp_pm_subflow_established()`, `mptcp_pm_add_addr_received()`, `mptcp_pm_rm_addr_received()`, and `mptcp_pm_worker()` convert protocol events into PM actions or deferred work bits.
- Dependencies: heavy use of `protocol.h`, MIB stats, connection/subflow lists, timers, RCU, and backend hooks such as `__mptcp_pm_kernel_worker()`.
- Risks/study notes: PM state is split across socket lock, PM spinlock, and timers; address-signal bookkeeping (`addr_signal`, anno list, counters) is easy to desynchronize; retry timer logic adapts to active subflow RTOs and can affect signaling latency materially.
