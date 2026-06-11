# Research: sources/bpf-next/include/trace/events/gpu_mem.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/gpu_mem.h`
- Purpose: single tracepoint for reporting total GPU-addressable memory usage changes globally or per process.
- Important symbols/config: `gpu_mem_total(gpu_id, pid, size)` where `pid == 0` denotes global totals and positive `pid` denotes per-process totals.
- Dependencies/integration: generic instrumentation contract for GPU drivers; no driver-private structs are referenced, making it a cross-driver tracing ABI.
- Risks/study notes: semantics depend on drivers emitting events consistently on alloc/free/import/unimport paths; it reports totals, not deltas or allocation identities, so sampling interpretation matters.
