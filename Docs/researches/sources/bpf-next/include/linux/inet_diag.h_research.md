# Research: sources/bpf-next/include/linux/inet_diag.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/inet_diag.h`
Purpose: internal inet_diag netlink diagnostics interface for socket introspection and destruction.  
Important symbols: `struct inet_diag_handler`, `struct inet_diag_dump_data`, helpers to fill diagnostic messages, attribute-size calculator, and register/unregister functions.  
Dependencies/integration: ties together netlink callbacks, socket structures, optional BPF storage diagnostics, cgroup data, and protocol-specific handlers.  
Risks/study notes: handler contracts are low-level and netlink-facing; optional fields under `CONFIG_SOCK_CGROUP_DATA` and IPv6 change message sizing and filtering behavior.
