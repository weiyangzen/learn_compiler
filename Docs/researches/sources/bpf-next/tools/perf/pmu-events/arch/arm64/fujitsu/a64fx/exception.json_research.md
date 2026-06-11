# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/exception.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/exception.json`
This is the A64FX exception-event whitelist. It exposes the standard set `EXC_TAKEN`, `EXC_UNDEF`, `EXC_SVC`, `EXC_PABORT`, `EXC_DABORT`, `EXC_IRQ`, `EXC_FIQ`, `EXC_SMC`, and `EXC_HVC`, all via shared architectural names. Its integration role is straightforward exception observability; the main limitation is that it lacks the richer trap/locality taxonomy seen in Neoverse V3.
