# Research: sources/bpf-next/arch/sparc/lib/copy_page.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/copy_page.S`
UltraSPARC `copy_user_page` with temporary TLB mappings for both source and destination plus two possible copy implementations selected by patching `cheetah_copy_page_insn`. The visible code uses either a VIS-half streaming path or an ASI block-copy path, manipulates preemption count and DMMU state, and flushes/demaps both temporary mappings at the end. Integration role is the default copy-page primitive; risks are especially high because of mixed MMU, VIS, and runtime patch logic.
