# Research: sources/bpf-next/arch/powerpc/kernel/rtas.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/rtas.c`
- Purpose: central RTAS subsystem: function-token registry, firmware call serialization/entry, retry helpers, error-log fetching, userspace `sys_rtas`, power/sensor/indicator helpers, reboot/poweroff hooks, and early RTAS initialization.
- Important symbols: `struct rtas_function` and `rtas_function_table[]` encode known RTAS methods, syscall allowlisting, buffer-shape filters, and per-function sequence locks; `rtas_call()` is the synchronized main API; `rtas_call_unlocked()` is for explicit exceptions; `rtas_busy_delay[_time]()` formalize busy/extended-delay handling; `block_rtas_call()` constrains `sys_rtas`; `rtas_initialize()` discovers `/rtas` and allocates the userspace RMO buffer.
- Dependencies: OF tree, memblock, xarray, spinlocks/mutexes, security lockdown hooks, tracepoints, platform power management, RTAS entry assembly, and pSeries error logging.
- Integration role: everything else in this subset depends on it, either through token lookup, common call marshaling, retry semantics, the RMO user buffer, or platform termination hooks.
- Risks: concurrency is subtle: most RTAS calls serialize on `rtas_lock`, while some methods additionally require per-function mutexes to prevent interleaved sequences; `sys_rtas` remains high-risk and is defended via token allowlists plus RMO-range checks; error handling mixes RTAS status codes and Linux errno conventions; early-boot and real-mode cases intentionally bypass some safety features.
- ABI/tooling notes: token lookup is binary-search-based, so `rtas_function_table` ordering is correctness-critical; visible code includes two designated initializers that appear malformed (`[RTAS_FNIDX__IBM_RECEIVE_HVPIPE_MSG] {` and `[RTAS_FNIDX__IBM_SEND_HVPIPE_MSG] {` missing `=`), which is a direct compile-risk in the shown source.
- Study notes: read this together with `rtas_entry.S`, `rtasd.c`, and `rtas_flash.c`; those files are consumers of the locking, retry, and RMO conventions defined here.
