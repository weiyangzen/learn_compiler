# Research: sources/bpf-next/fs/lockd/svcproc.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/svcproc.c`
- Purpose: legacy NLM v1/v3 RPC procedure implementations and procedure tables. It decodes classic `struct nlm_args`, acquires host/file state, dispatches core lock/share operations, and adapts internal status codes to wire-visible statuses.
- Important symbols/config: `cast_status()` is the key compatibility shim; with `CONFIG_LOCKD_V4` it preserves extra statuses, otherwise it collapses internal values like `nlm__int__stale_fh` into older errors. `nlmsvc_retrieve_args()` centralizes host lookup, NSM monitoring, file lookup, and `file_lock` setup. `nlmsvc_procedures[]`, `nlmsvc_version1`, and `nlmsvc_version3` define the RPC ABI surface.
- Dependencies/integration: uses decode/encode helpers from `xdr.c`, core operations from `svclock.c` / `svcshare.c`, and callback RPC helpers (`nlm_async_reply`). Shared dispatch is `nlmsvc_dispatch()` from `svc.c`.
- Risks: v1/v3 wire compatibility forces status squashing, which can hide richer failure causes; `_MSG` handlers first look up the host again and then invoke a second function to fill the reply, so host/file ownership and error paths are subtle; `FREE_ALL` intentionally skips file lookup, so `nlmsvc_retrieve_args(..., NULL)` behavior matters.
- Study notes: compared with `svc4proc.c`, this file shows the pre-xdrgen path: single `struct nlm_args`, manual XDR sizing constants (`Ck`, `St`, `No`, `Rg`), and fewer explicit range checks in the procedure layer.
