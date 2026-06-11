# Research: sources/bpf-next/tools/perf/util/machine.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/machine.c`
- Purpose: one of perf’s core runtime modules for machine/thread/DSO/map lifecycle, perf event ingestion, kernel map construction, and callchain/memory-symbol resolution.
- Important symbols/config:
  - Machine lifecycle: `machine__init()`, `machine__exit()`, `machine__new_host()`, `machine__new_live()`, `machine__new_kallsyms()`, `machines__add/find/findnew`.
  - Event processing: `machine__process_*` handlers for `COMM`, `MMAP/MMAP2`, `FORK/EXIT`, `KSYMBOL`, `TEXT_POKE`, namespaces, cgroups, AUX, switch, lost samples; `machine__process_event()` dispatches by record type.
  - Kernel mapping: `machine__create_kernel_maps()`, module discovery, kallsyms loading, guest kernel handling, x86_64 entry trampoline mapping, extra kernel maps.
  - Resolution: `sample__resolve_mem()`, `sample__resolve_bstack()`, `__thread__resolve_callchain()` and many helpers for LBR stitching, inline expansion, srcline lookup, unwind integration.
  - State helpers: current TID per CPU, kernel-vs-user cpumode correction, lock-function range caching.
- Dependencies: nearly every major perf util subsystem: `maps`, `dso`, `thread`, `symbol`, `perf_env`, synthetic events, unwind backends, BPF events, callchain cursor, cgroup handling, filesystem parsing.
- Integration role: this is the glue between raw perf records and symbolic analysis. It builds address spaces, keeps thread state consistent, and translates samples into symbolized callchains and memory references.
- Risks:
  - High complexity and many partially ordered event assumptions; out-of-order/lost events are explicitly tolerated but can leave degraded state.
  - Guest/host/kernel/module handling is full of environment-dependent branches and optional data sources (`/proc/kallsyms`, `/proc/modules`, guest mounts, build-id tables).
  - Callchain resolution mixes LBR, branch callstacks, inline expansion, srclines, unwinders, and arch quirks; regressions are likely here.
  - `machine__init()` returns `0` even on error after cleanup, which is unusual and worth verifying against callers.
- Study notes: break study into three slices: machine/container state, event ingestion, and callchain resolution. For callchains, follow `thread__resolve_callchain_sample()` and `resolve_lbr_callchain_sample()` separately.
