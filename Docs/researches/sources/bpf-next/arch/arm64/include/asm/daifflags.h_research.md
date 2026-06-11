# Research: sources/bpf-next/arch/arm64/include/asm/daifflags.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/daifflags.h`
Purpose: full exception-mask save/restore/inherit helpers spanning DAIF and optional GIC PMR priority masking. Key symbols: `local_daif_mask/save/restore/inherit`, `DAIF_*` masks. Depends on tracing hooks, cpufeature queries, GIC PMR accessors, and `pt_regs`; integrates with interrupt/exception entry-exit code. Risks/study: restore logic has separate paths for “IRQs disabled but async errors allowed”, which is easy to misuse if callers assume DAIF alone represents state.
