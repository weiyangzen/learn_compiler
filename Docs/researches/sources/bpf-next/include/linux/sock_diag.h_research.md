# Research: sources/bpf-next/include/linux/sock_diag.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/sock_diag.h`
Declares the socket diagnostic registration surface used by protocol-specific diag modules. `sock_diag_handler` provides `dump`, `get_info`, and `destroy` hooks keyed by address family, while `sock_diag_inet_compat` is a separate compat path for legacy inet handlers. Inline helpers derive netlink destroy multicast groups from `sk_family/sk_type/sk_protocol` and check listener presence before broadcasting. Study point: the cookie helpers (`sock_gen_cookie`, `sock_diag_check_cookie`, `sock_diag_save_cookie`) are part of identity validation, and `sock_gen_cookie()` wraps `__sock_gen_cookie()` with preemption disable/enable to stabilize per-socket state during generation.
