# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/other.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/other.json`
Catch-all table for miscellaneous pipeline-adjacent events that do not fit cleanly into cache/frontend/VM categories. Key families are `LOAD_DISPATCH.*`, snoop queue/request/response events (`SNOOPQ_REQUESTS*`, `SNOOP_RESPONSE.*`), aliasing/blocking events (`LOAD_BLOCK.OVERLAP_STORE`, `PARTIAL_ADDRESS_ALIAS`, `SB_DRAIN.ANY`), and queue pressure signals like `SQ_FULL_STALL_CYCLES`. It integrates as a supplemental diagnostics set for ordering, coherence, and rename behavior; several entries are constrained to counter `0` and some use `CounterMask=1` to turn occupancy into cycle-count style events. Risk is misuse of “outstanding” versus “*_NOT_EMPTY” variants, since the former are counts while the latter are effectively cycle predicates.
