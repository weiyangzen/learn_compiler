# Research: sources/bpf-next/arch/powerpc/boot/cuboot-katmai.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot-katmai.c`
Purpose: Katmai-specific old U-Boot wrapper for 440SP-like hardware. Key symbols: `BSS_STACK(4096)`, `katmai_fixups()`, `platform_init()`. Dependencies: DCR/register helpers, 4xx/44x clock and memory fixup helpers, DT helpers. Role: sets fixed `sysclk`, reuses `ibm440spe_fixup_clocks()`, fixes memory size, one MAC by index, and EBC ranges. Risks/study: hardcoded clocks and the comment explicitly notes reused 440GX-like logic rather than exact 440SP-specific handling.
