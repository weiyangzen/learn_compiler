# Research: sources/bpf-next/fs/lockd/clntproc.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/clntproc.c`
- Purpose: main client-side NLM RPC procedure driver for TEST/LOCK/UNLOCK/CANCEL/RECLAIM flows.
- Important symbols: `nlmclnt_proc()` dispatches fcntl-style commands; `nlm_alloc_call()` / `nlmclnt_release_call()` manage `struct nlm_rqst`; `nlmclnt_setlockargs()` fills wire arguments; `nlmclnt_call()` is the synchronous RPC/retry/grace loop; `nlm_async_call()` and `nlm_async_reply()` wrap async SunRPC tasks; `nlmclnt_lock()`, `nlmclnt_unlock()`, `nlmclnt_cancel()`, and `nlmclnt_reclaim()` implement operation-specific behavior; `nlm_stat_to_errno()` maps wire status to kernel errno.
- Dependencies/configuration: uses SunRPC, NFS file credentials/handles, `struct nlm_host`, `nsm_local_state`, `nlmclnt_wait()` from `clntlock.c`, and callback hooks from `struct nlmclnt_operations`.
- Integration role: central client control plane translating Linux file-lock requests into NLM RPCs and synchronizing remote decisions with local VFS lock state.
- Risks: lock flow is subtle because local VFS lock state is manipulated before and after remote RPCs; blocking lock cancellation uses async retries; server grace-period handling is intertwined with reboot recovery; pseudopid lockowner allocation must stay stable across operations.
- Study notes: the comments around `nlmclnt_lock()` explain a historical interoperability workaround; follow the `fl->fl_ops` private lockowner lifecycle carefully.
