# Research: sources/bpf-next/arch/powerpc/sysdev/xive/Makefile

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xive/Makefile`
- Purpose: build wiring for XIVE support.
- Key symbols/config: always builds `common.o`; conditionally builds `native.o` and `spapr.o`.
- Dependencies/integration/risks: the directory’s runtime behavior is split by the same config choices exposed in `Kconfig`.
