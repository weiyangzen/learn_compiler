# Research: sources/bpf-next/arch/x86/xen/multicalls.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/multicalls.c`
- Purpose: per-CPU batching layer for Xen hypercalls.
- Important symbols: `struct mc_buffer`, `xen_mc_flush()`, `__xen_mc_entry()`, `xen_mc_extend_args()`, `xen_mc_callback()`, debug mode `xen_mc_debug`.
- Behavior: accumulates up to `MC_BATCH` multicall entries with argument storage and deferred callbacks, flushing when full or explicitly requested. Single-entry batches bypass the multicall hypercall and invoke `xen_single_call()` directly.
- Dependencies/integration: heavily used by PV MMU, descriptor, and other low-level Xen code to amortize hypercall costs.
- Risks: callers must be non-preemptible; buffer exhaustion triggers flushes; any negative multicall result is treated as a kernel bug and reported loudly. Debug mode captures caller/argument metadata but adds memory and copy overhead.
- Study notes: understanding this file makes the MMU code much easier to follow because many “write” helpers only queue work until a lazy-mode flush.
