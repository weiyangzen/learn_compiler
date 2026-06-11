# Research: sources/bpf-next/arch/x86/entry/Makefile

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/entry/Makefile`
Purpose: build rules for x86 low-level entry code.

Important symbols/configuration: disables KASAN/UBSAN/KCOV; removes ftrace flags from `syscall_32.o`/`syscall_64.o`; adds `-fno-stack-protector` to syscall objects and `entry_fred.o`; selects objects by `$(BITS)`, `CONFIG_X86_FRED`, `CONFIG_IA32_EMULATION`, and `CONFIG_PREEMPTION`.

Dependencies/integration: drives compilation of [entry.S], [entry_32.S], generated `entry_$(BITS).o`/`syscall_$(BITS).o`, and subdirs `vdso/` and `vsyscall/`.

Risks/study notes: the explicit sanitizer/ftrace/stack-protector settings are part of the ABI and reliability story for entry code, not mere performance tweaks.
