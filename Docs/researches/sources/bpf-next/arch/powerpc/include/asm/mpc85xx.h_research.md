# Research: sources/bpf-next/arch/powerpc/include/asm/mpc85xx.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/mpc85xx.h`
Identifier/macro header for MPC85xx-family SoCs. It provides revision extractors (`SVR_REV`, `SVR_MAJ`, `SVR_MIN`, `SVR_SOC_VER`) and a long list of SVR constants for many P/T/C/B/G families. Integration role is SoC detection and feature branching in board/platform code. Risk/study note: these are raw numeric IDs; any new silicon support usually starts by extending this list.
