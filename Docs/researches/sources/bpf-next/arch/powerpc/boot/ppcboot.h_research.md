# Research: sources/bpf-next/arch/powerpc/boot/ppcboot.h

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/ppcboot.h`
Purpose: old PPCBoot/U-Boot `bd_t` layout with target-dependent fields. Key symbols: `struct bd_info`, `TARGET_*`-controlled members like `bi_enet1addr`, `bi_cpmfreq`, `bi_plb_busfreq`, `bi_phynum`. Dependencies: compile-time target defines set by each wrapper before inclusion. Role: firmware ABI description for all `cuboot-*` files. Risks/study: structure layout changes with `TARGET_*` macros, so the right defines before include are mandatory.
