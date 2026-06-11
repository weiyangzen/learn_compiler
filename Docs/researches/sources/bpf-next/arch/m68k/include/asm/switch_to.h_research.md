# Research: sources/bpf-next/arch/m68k/include/asm/switch_to.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/switch_to.h`
Purpose: inline `switch_to()` wrapper around assembly `resume`. Key symbols: `resume` entry point, register assignments for `prev/next/last`. Integration/risk/study: scheduler ABI is encoded here; comments document required register conventions.
