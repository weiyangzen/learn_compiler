# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/frontend.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/frontend.json`
- Purpose: Ivy Bridge frontend delivery/fetch catalog covering BACLEARS, DSB/MITE/MS switching, IDQ delivery modes, instruction-cache behavior, and frontend underdelivery.
- Important symbols/config: `IDQ.*` is the dominant family, with meaning altered by `CounterMask`, `EdgeDetect`, and sometimes the same `UMask` reused for cycles, uops, and occurrences. `DSB2MITE_SWITCHES.*`, `ICACHE.*`, and `IDQ_UOPS_NOT_DELIVERED.*` are key topdown inputs.
- Dependencies: later metrics depend directly on these definitions for fetch-latency, fetch-bandwidth, DSB coverage, microcode-sequencer activity, and branch resteer analysis.
- Integration role: this file is the frontend half of Ivy Bridge topdown decomposition, complementing cache/memory/backend event files.
- Risks: several entries intentionally reinterpret the same hardware event with different perf modifiers; if a consumer ignores `CounterMask`, `Invert`, or `EdgeDetect`, semantics change materially. The file also mixes counts of uops, counts of cycles, and counts of transitions under the same event family names.
- Study notes: study by delivery path: DSB, MITE, MS, then underdelivery and I-cache stalls. `IDQ.MS_*` versus `IDQ.MS_SWITCHES` is a useful distinction between sustained microcode delivery and switch penalties.
