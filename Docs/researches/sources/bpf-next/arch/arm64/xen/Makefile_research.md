# Research: sources/bpf-next/arch/arm64/xen/Makefile

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/xen/Makefile`
- Purpose: builds ARM64 Xen support objects.
- Key symbols: `xen-arm-y` reuses common ARM Xen objects; `obj-y := xen-arm.o hypercall.o`.
- Dependencies/integration: links ARM64-specific assembly wrappers with shared ARM Xen code.
- Risks: path-based reuse means ARM and ARM64 build assumptions must stay compatible.
- Study notes: minimal file; object composition is the main information.
