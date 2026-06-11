# Research: sources/bpf-next/scripts/ipe/polgen/Makefile

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/ipe/polgen/Makefile`
Purpose: host-tool build file for the `polgen` executable. Important configuration is `hostprogs-always-y := polgen` and extra include paths into kernel `include` and `include/uapi`. Integration role: ensures `polgen.c` is built as a host utility with access to kernel headers. Risk/study note: include search order may matter if host and kernel headers define overlapping names.
