# Research: sources/bpf-next/arch/powerpc/platforms/85xx/stx_gp3.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/stx_gp3.c`
- Purpose/role: STX GP3 board support with MPIC + CPM2 PIC init and basic CPU info reporting.
- Key symbols/deps: `stx_gp3_pic_init()`, `stx_gp3_setup_arch()`, optional `cpm2_reset()`, `stx_gp3_show_cpuinfo()`.
- Risks/study notes: another straightforward board file; CPM2 enablement is the main differentiator.
