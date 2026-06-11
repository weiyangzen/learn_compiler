# Research: sources/bpf-next/arch/x86/include/asm/purgatory.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/purgatory.h`
- Minimal declaration wrapper for `purgatory()`, pulling in Linux purgatory support for kexec/kdump handoff code.
- Integration role is binary handoff code invoked outside normal kernel flow. Risk/study note: symbol is assembly- and boot-path-oriented, so call sites must respect purgatory’s special execution environment.
