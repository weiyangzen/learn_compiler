# Research: sources/bpf-next/arch/csky/boot/Makefile

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/boot/Makefile`
- Purpose: boot-image build rules for csky.
- Key symbols: produces `Image`, compressed `zImage`, and U-Boot `uImage`; compression backend selected from `CONFIG_KERNEL_*`; `UIMAGE_LOADADDR` derived from `_start`.
- Dependencies/integration: invoked by top-level arch Makefile.
- Risks: depends on correct `objcopy`, compression, and `nm` output.
- Study notes: pure packaging stage, not execution logic.
