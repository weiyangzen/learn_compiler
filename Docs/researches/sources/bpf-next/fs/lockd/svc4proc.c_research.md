# Research: sources/bpf-next/fs/lockd/svc4proc.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/svc4proc.c`
- Purpose: NLMv4 RPC procedure implementations and the v4 procedure table. It translates xdrgen-generated v4 wire structs into legacy lockd internal types, runs core lock/share operations, and emits synchronous or async callback-style replies.
- Important symbols/config: wrapper structs such as `nlm4_lockargs_wrapper` embed xdrgen types first and carry legacy `nlm_lock`/`nlm_cookie` side data; `static_assert(offsetof(..., xdrgen) == 0)` protects ABI assumptions for the dispatch layer. `nlm4svc_procedures[]` maps each `NLMPROC4_*` to decode/encode functions and storage sizes; `nlmsvc_version4` exports the service version descriptor.
- Dependencies/integration: depends on `nlm4xdr_gen.h` decode/encode helpers, generic core helpers from `svclock.c`/`svcshare.c` (`nlmsvc_lock`, `nlmsvc_unlock`, `nlmsvc_share_file`, `nlmsvc_cancel_blocked`), host lookup/monitoring hooks, and `nlmsvc_dispatch()` from `svc.c`. Async procedures route through `nlm4svc_callback()` and `nlm_async_reply()`.
- Risks: many conversions are manual and duplicated (`nlm4svc_lookup_file`, `nlm4_lock_to_nlm_lock`, `nlm4_netobj_to_cookie`), so length/range validation is easy to miss; callback ownership is subtle because `nlm4svc_callback()` consumes the host reference; grace-period handling differs across lock/share/unshare paths and is easy to regress.
- Study notes: `nlm4svc_lookup_file()` is the key bridge from wire lock to `struct file_lock`; it enforces `OFFSET_MAX` bounds and sets `fl_lmops = &nlmsvc_lock_operations`. The `_MSG` procedures are not “fire and forget”; they compute a response into `struct nlm_res` and send it asynchronously via the paired `*_RES` callback.
