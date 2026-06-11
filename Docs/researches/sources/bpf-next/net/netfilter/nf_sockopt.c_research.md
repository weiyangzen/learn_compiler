# Research: sources/bpf-next/net/netfilter/nf_sockopt.c

Source group: `group-004111-753dc8b0a530`
Grouped report: `Docs/researches/groups/group-004111-753dc8b0a530_research.md`

## `sources/bpf-next/net/netfilter/nf_sockopt.c`
Purpose: Registry and dispatch layer for Netfilter-specific socket options. It lets subsystems register protocol-family-specific `set`/`get` opt ranges and routes userspace sockopt calls to the correct module.

Important symbols/configuration:
- Global registry protected by `nf_sockopt_mutex` and `nf_sockopts` list.
- `overlap()`: checks exclusive numeric range collisions.
- `nf_register_sockopt()`: rejects overlapping `[set_optmin,set_optmax)` or `[get_optmin,get_optmax)` ranges for the same `pf`.
- `nf_unregister_sockopt()`: removes an ops block from the list.
- `nf_sockopt_find()`: scans registry, grabs module ref via `try_module_get`, and returns the handler covering the requested value/range.
- `nf_setsockopt()` / `nf_getsockopt()`: thin dispatch wrappers that call `ops->set`/`ops->get` and then `module_put`.

Dependencies:
- `struct nf_sockopt_ops` from netfilter headers, including function pointers, owner module, protocol family, and numeric range definitions.
- Standard kernel module refcounting and mutex/list APIs.

Integration role:
- Acts as shared plumbing for netfilter modules exposing sockopts to userspace.
- Enforces non-overlapping numeric ownership per address family to avoid ambiguous dispatch.

Risks:
- Range logic is exclusive on upper bounds; incorrect module registrations can silently miss intended values.
- `nf_sockopt_find()` takes a module reference before final range match within a same-`pf` entry and drops it if not chosen; registration code must keep `owner` valid.
- No namespace-aware registry here; behavior is global within the kernel instance.

Study notes:
- Important to read the caller side in protocol stack sockopt handling to see where `pf` and `val` originate.
- The `sk` parameter is unused in lookup but passed through to handlers, so subsystem policy lives in registered callbacks.
