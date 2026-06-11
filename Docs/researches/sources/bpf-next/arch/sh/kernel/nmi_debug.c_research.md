# Research: sources/bpf-next/arch/sh/kernel/nmi_debug.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/nmi_debug.c`
- Purpose: boot-parameter-driven NMI debugging helper; `nmi_debug=` registers a die notifier and can print task state, registers, add debounce delay, or turn the NMI into `NOTIFY_BAD`.
- Integration: pure diagnostics layer over `DIE_NMI`. Risk/study: parameter parsing mutates the input string in place and enables the notifier whenever the option is present.
