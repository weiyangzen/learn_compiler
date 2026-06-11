# Research: sources/bpf-next/include/linux/sunrpc/debug.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/debug.h`
Purpose: compile-time and runtime SUNRPC debug plumbing. Important symbols/config: global masks `rpc_debug`, `nfs_debug`, `nfsd_debug`, `nlm_debug`; macros `dprintk`, `dfprintk`, `dfprintk_rcu`; and `CONFIG_SUNRPC_DEBUG`/`CONFIG_SUNRPC_DEBUG_TRACE` gated sysctl/debugfs APIs. Dependencies/integration: uses printk or trace_printk when enabled, otherwise falls back to `no_printk` to preserve format checking. Risks/study notes: debug code paths are configuration-sensitive; the RCU-print variant assumes the referenced state is safe under `rcu_read_lock()`.
