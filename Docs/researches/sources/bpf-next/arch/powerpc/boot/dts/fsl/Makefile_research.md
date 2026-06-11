# Research: sources/bpf-next/arch/powerpc/boot/dts/fsl/Makefile

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/dts/fsl/Makefile`
Purpose: Freescale DTB build list. Key symbols/config: `dtb-$(CONFIG_OF_ALL_DTBS)` over all local DTS files. Dependencies: kbuild macros. Role: subdir companion to the parent DT makefile. Risks/study: wildcard-based inclusion means any DTS dropped here becomes part of “all DTBs”.
