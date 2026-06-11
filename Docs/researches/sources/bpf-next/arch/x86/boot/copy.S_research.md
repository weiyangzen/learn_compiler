# Research: sources/bpf-next/arch/x86/boot/copy.S

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/copy.S`
16-bit real-mode assembly implementations of `memcpy`, `memset`, `copy_from_fs`, and `copy_to_fs` using `rep movs/stos` and temporary segment register switching. These are foundational helpers for setup-mode code that reads BIOS memory and video memory; the main study point is their calling convention and reliance on 16-bit segmented execution.
