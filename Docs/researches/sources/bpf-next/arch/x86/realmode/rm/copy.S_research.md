# Research: sources/bpf-next/arch/x86/realmode/rm/copy.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/copy.S`
Purpose: wrapper around `arch/x86/boot/copy.S` for low-level copy helpers in the realmode image. Dependencies/integration: shared boot-time assembly reused by wakeup/trampoline code. Risks/study notes: semantics come from the included file; address-size assumptions must remain compatible with the realmode link environment.
