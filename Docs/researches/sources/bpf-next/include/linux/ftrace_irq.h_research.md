# Research: sources/bpf-next/include/linux/ftrace_irq.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/ftrace_irq.h`
Purpose: tiny helper layer that notifies hwlat/osnoise tracers on NMI entry/exit. Key symbols/configuration: `ftrace_nmi_enter()`, `ftrace_nmi_exit()`, guarded by `CONFIG_HWLAT_TRACER` and `CONFIG_OSNOISE_TRACER`. Dependencies/integration: calls externally defined tracer callbacks if corresponding runtime booleans are enabled. Risks/study notes: simple but latency-sensitive; behavior is entirely compile-time and runtime gated.
