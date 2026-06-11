# Research: sources/bpf-next/arch/x86/entry/vsyscall/vsyscall_64.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vsyscall/vsyscall_64.c`
- Purpose and key symbols: full legacy vsyscall emulation engine; manages modes `EMULATE/XONLY/NONE`, parses boot param `vsyscall=`, emulates `gettimeofday/time/getcpu` from fixed addresses, and exposes helpers for PF/GP handling plus pseudo-VMA accessors.
- Dependencies, integration, risks, study notes: integrates with page-fault/general-protection handlers, seccomp, signal delivery, fixmap page setup, and tracing; main risks are ABI compatibility vs security tradeoffs, special handling for `LASS`, and the fact that this emulates returns by manually advancing `RIP/RSP`.
