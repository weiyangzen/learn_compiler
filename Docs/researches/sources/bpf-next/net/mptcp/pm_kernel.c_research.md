# Research: sources/bpf-next/net/mptcp/pm_kernel.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/pm_kernel.c`
- Purpose: built-in kernel path manager backend with per-netns endpoint database, generic-netlink handlers, endpoint-driven subflow/signal orchestration, and kernel-PM-specific worker logic.
- Important symbols/config: `struct pm_nl_pernet` stores endpoint list, ID bitmap, counters, and limits; defaults are set in `pm_nl_init_net()` with `limit_extra_subflows = 2`; endpoint caps are bounded by `MPTCP_PM_ADDR_MAX` (`8`).
- Netlink/control role: implements handlers declared in `mptcp_pm_gen.h` for add/delete/flush/get/dump/set-limits/set-flags; validates endpoint flag combinations, allocates endpoint IDs, and optionally creates per-endpoint kernel listen sockets for port-signaled endpoints.
- Runtime PM role: `mptcp_pm_create_subflow_or_signal_addr()` decides when to announce addresses or create subflows based on endpoint flags (`SIGNAL`, `SUBFLOW`, `FULLMESH`, `LAMINAR`), remote-deny-ID0 state, and per-connection counters/bitmaps.
- Dependencies: generic netlink, pernet ops, endpoint address parsing/fill helpers from elsewhere, PM common layer in `pm.c`, and core MPTCP socket/subflow helpers.
- Risks/study notes: many moving parts around ID0 special handling, endpoint replacement, RCU-protected endpoint list mutation, and synchronizing endpoint removal with live connections; the listen-socket creation path reassigns lock classes to avoid lockdep issues, which is a nontrivial kernel-integration detail.
