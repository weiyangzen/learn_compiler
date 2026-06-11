# Research: sources/bpf-next/arch/x86/entry/vsyscall/Makefile

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vsyscall/Makefile`
- Purpose and key symbols: build wiring for legacy 64-bit vsyscall support, producing `vsyscall_64.o` and `vsyscall_emu_64.o` when `CONFIG_X86_VSYSCALL_EMULATION` is enabled.
- Dependencies, integration, risks, study notes: gates all code for legacy fixed-address vsyscall emulation; config choice directly affects whether the compatibility path exists.
