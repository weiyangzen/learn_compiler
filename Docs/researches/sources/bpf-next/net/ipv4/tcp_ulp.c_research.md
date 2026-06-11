# Research: sources/bpf-next/net/ipv4/tcp_ulp.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

## `sources/bpf-next/net/ipv4/tcp_ulp.c`
Purpose: registry and attachment logic for pluggable TCP upper-layer protocols (ULPs).

Important symbols/configuration:
- Global registry: `tcp_ulp_list`, protected by `tcp_ulp_list_lock` and RCU traversal.
- Discovery/autoload: `tcp_ulp_find()`, `__tcp_ulp_find_autoload()`.
- Registry API: `tcp_register_ulp()`, `tcp_unregister_ulp()`, `tcp_get_available_ulp()`.
- Per-socket attachment/cleanup: `tcp_set_ulp()`, `__tcp_set_ulp()`, `tcp_update_ulp()`, `tcp_cleanup_ulp()`.

Dependencies and integration role:
- Relies on `struct tcp_ulp_ops` callbacks, module refcounting, and optional module autoload (`request_module("tcp-ulp-%s")`).
- Stores active ULP in `icsk->icsk_ulp_ops`.
- Clears `SOCK_SUPPORT_ZC` on attachment, indicating ULPs may invalidate generic zero-copy support assumptions.

Risks:
- Attachment is one-shot: `-EEXIST` if a ULP is already attached.
- Listener restrictions depend on `ulp_ops->clone`; non-clonable ULPs cannot attach to `TCP_LISTEN`.
- Correct module lifetime depends on matching `try_module_get()` / `module_put()` across init and cleanup paths.

Study notes:
- This file is registry/plumbing only; the substantive behavior lives in specific ULP implementations elsewhere.
- The `update` and `release` callbacks are the main integration hooks to inspect next.
