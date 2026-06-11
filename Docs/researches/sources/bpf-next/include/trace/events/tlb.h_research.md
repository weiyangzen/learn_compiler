# Research: sources/bpf-next/include/trace/events/tlb.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/tlb.h`
- Purpose: single tracepoint for TLB flush events with a normalized flush reason taxonomy.
- Important symbols/config: `TLB_FLUSH_REASON` macro list is used twice, first for `TRACE_DEFINE_ENUM`, then for printable symbol mapping; event payload is just `reason` plus `pages`.
- Dependencies/integration: low-level MM/arch code can emit one standardized event while user space gets symbolic reason names.
- Risks/study notes: the reason enum list forms part of the trace ABI; adding/reordering reasons affects tooling expectations.
