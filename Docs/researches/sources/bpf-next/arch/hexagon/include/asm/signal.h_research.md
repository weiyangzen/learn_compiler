# Research: sources/bpf-next/arch/hexagon/include/asm/signal.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/signal.h`
Purpose: signal delivery declarations. Key items: exports `__rt_sigtramp_template` and `do_signal()`, then imports generic signal definitions. Dependencies/integration: used by signal setup/return code and vDSO trampoline installation. Risks/study: trampoline template size is assumed to be two words.
