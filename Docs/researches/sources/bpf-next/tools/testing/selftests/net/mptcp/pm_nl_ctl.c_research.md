# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/pm_nl_ctl.c

Source group: `group-004648-ad178ea68de4`
Grouped report: `Docs/researches/groups/group-004648-ad178ea68de4_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/pm_nl_ctl.c`
- Purpose: low-level userspace control tool for the MPTCP generic-netlink path manager API; it acts as both test helper and reference client for endpoint, limits, event, announce/remove, and subflow operations.
- Important symbols/config: command dispatcher in `main()`, generic-netlink family resolution via `resolve_mptcp_pm_netlink()`, and per-command builders such as `add_addr()`, `announce_addr()`, `remove_addr()`, `csf()`, `dsf()`, `set_flags()`, `get_set_limits()`, `capture_events()`.
- Key mechanics: requests are manually assembled into netlink/genetlink messages using `init_genl_req()` plus nested `rtattr`s; `do_nl_req()` sends and optionally receives replies, with `nl_error()` decoding extended ACKs; `capture_events()` joins the MPTCP PM multicast group and prints parsed events in a grep-friendly `key:value` line format.
- Dependencies: Linux generic netlink and `linux/mptcp.h`, rtnetlink attribute macros, socket APIs, `inet_pton`/`inet_ntop`, and interface index helpers.
- Integration role: core binary backend for most shell tests when not using `ip mptcp`; its stdout format is intentionally consumed by parsers in `mptcp_lib.sh`, `pm_netlink.sh`, `userspace_pm.sh`, and `mptcp_join.sh`.
- Risks: hand-built netlink messages are ABI-sensitive; many parsers assume fixed textual output; some argument parsing mutates strings with `strtok()`, and several commands exit on malformed input rather than returning structured errors.
- Study notes: `capture_events()` and `print_addr()` are the main text-format contracts; `add_addr()`/`set_flags()` show kernel flag validation rules such as rejecting `signal+fullmesh` and requiring `signal` when a port is supplied.
