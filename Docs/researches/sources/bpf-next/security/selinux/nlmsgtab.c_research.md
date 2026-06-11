# Research: sources/bpf-next/security/selinux/nlmsgtab.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/nlmsgtab.c`
Purpose: maps userspace netlink message types to SELinux permissions for audited authorization checks.

Important symbols/configuration: static tables for route, tcpdiag, xfrm, and audit message families; `selinux_nlmsg_lookup()` optionally collapses checks to extended-permission umbrella ops when `selinux_policycap_netlink_xperm()` is enabled; `BUILD_BUG_ON()` assertions enforce that kernel message enums still match the curated tables.

Dependencies/integration: depends on `flask.h`, `av_permissions.h`, and policycap helpers from `security.h`; called when SELinux authorizes netlink sends against socket security classes.

Risks/study notes: table maintenance is brittle by design, and kernel enum growth requires explicit updates; unhandled classes return `-ENOENT`, which callers must treat as “no userspace messaging allowed / unknown class,” not a transient error.
