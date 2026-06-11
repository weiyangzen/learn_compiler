# Research: sources/bpf-next/net/ipv4/inet_diag.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/inet_diag.c`
- Purpose: AF_INET/AF_INET6 SOCK_DIAG implementation for querying, dumping, and optionally destroying INET sockets over netlink.
- Important symbols: `inet_diag_lock_handler()` dynamically loads or references protocol-specific `inet_diag_handler`s; `inet_diag_msg_common_fill()` and `inet_diag_msg_attrs_fill()` serialize core socket identity and attributes; `inet_sk_diag_fill()` builds the per-socket diagnostic netlink message including timers, memory info, congestion control, and protocol-specific info.
- Filtering: `inet_diag_bc_run()` executes bytecode filters over a compact `inet_diag_entry`; `inet_diag_bc_audit()` validates filter structure, operand sizes, and privileged operations such as mark matching.
- Dependencies and configuration: uses `sock_diag`, netlink dump APIs, protocol handler table `inet_diag_table`, BPF socket storage diagnostics, cgroup/classid fields, and conditional IPv6 / cgroup config blocks.
- Integration role: acts as a generic dispatcher while delegating protocol-specific detail to registered handlers via `dump`, `dump_one`, `idiag_get_info`, `idiag_get_aux`, and `destroy`.
- Risks and study notes: bytecode validation is security-sensitive; handler module lifetime is protected with `try_module_get()`/`module_put()`; dump sizing can retry via `cb->min_dump_alloc` when BPF storage attrs exceed the current skb capacity.
