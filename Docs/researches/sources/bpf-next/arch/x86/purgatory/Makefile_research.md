# Research: sources/bpf-next/arch/x86/purgatory/Makefile

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/purgatory/Makefile`
Build rules for the standalone kexec purgatory binary, including custom compiler/linker flags, removal of LTO/PGO/ftrace/stack protector/CFI/retpoline features, and creation of both relocatable (`purgatory.ro`) and check (`purgatory.chk`) outputs. This is binary-tooling critical: the file documents why normal kernel codegen assumptions are invalid for kexec purgatory.
