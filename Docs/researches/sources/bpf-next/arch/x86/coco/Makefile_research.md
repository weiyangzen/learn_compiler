# Research: sources/bpf-next/arch/x86/coco/Makefile

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/coco/Makefile`
Top-level Confidential Computing build rules that always include `core.o` and conditionally include `tdx/` and `sev/` subdirectories based on config. It is small, but it shows the feature split between generic CoCo capability plumbing and vendor-specific implementations.
