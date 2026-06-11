# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/userspace_pm.sh

Source group: `group-004648-ad178ea68de4`
Grouped report: `Docs/researches/groups/group-004648-ad178ea68de4_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/userspace_pm.sh`
- Purpose: end-to-end test of the userspace path-manager mode (`net.mptcp.pm_type=1`), validating emitted events and control actions such as announce/remove, subflow create/destroy, MP_PRIO, and listener lifecycle.
- Important symbols/config: namespace pair `ns1/ns2`, event files/PIDs, stored connection tokens/ports for both IPv4 and IPv6 sessions, randomized address IDs, and event constants copied from `mptcp_lib.sh` into shorter local names.
- Key mechanics: script initializes userspace PM mode, creates one veth link with multiple v4/v6 addresses, captures PM events with `mptcp_lib_events()`, establishes long-lived v4 and v6 MPTCP connections via `./mptcp_connect`, then drives `./pm_nl_ctl` commands and validates the resulting event fields with `verify_announce_event()`, `verify_remove_event()`, `verify_subflow_events()`, and `verify_listener_events()`.
- Dependencies: `mptcp_lib.sh`, `./mptcp_connect`, `./pm_nl_ctl`, `ip`, kernel `/proc/sys/net/mptcp/pm_type`, event support in the PM netlink API, and namespace helpers.
- Integration role: this is the dedicated userspace-PM scenario suite, exercising per-connection token-based management rather than the global kernel PM endpoint tables used elsewhere.
- Risks: event-order and timing sensitivity (`sleep 0.5`, fixed waits), persistent background listener/client/server processes, and dependence on exact event-field formatting from `pm_nl_ctl events`.
- Study notes: `make_connection()` is the setup hub because it captures tokens, client source ports, and server-side flags from netlink events; most later tests reuse those values rather than rediscovering connection state.
