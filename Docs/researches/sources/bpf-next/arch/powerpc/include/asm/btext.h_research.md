# Research: sources/bpf-next/arch/powerpc/include/asm/btext.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/btext.h`
Purpose: declarations for boot-time text console/display routines from `btext.c`. Used for early diagnostics before the normal console stack is available.
Key symbols/config: display discovery/setup/mapping (`btext_find_display`, `btext_setup_display`, `btext_map`), drawing/flush helpers, and `btext_prepare_BAT()` which is only meaningful on PPC32.
Integration/risk/study: This is early-boot, firmware-adjacent code, so mapping assumptions and init ordering matter. On PPC64, `btext_prepare_BAT()` is intentionally a stub.
