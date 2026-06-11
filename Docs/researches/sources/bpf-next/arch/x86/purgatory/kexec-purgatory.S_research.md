# Research: sources/bpf-next/arch/x86/purgatory/kexec-purgatory.S

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/purgatory/kexec-purgatory.S`
Assembler wrapper that embeds `purgatory.ro` verbatim into a symbolized `.rodata` blob and exports its size. Integration role is packaging the standalone purgatory image into the kernel for kexec loaders.
