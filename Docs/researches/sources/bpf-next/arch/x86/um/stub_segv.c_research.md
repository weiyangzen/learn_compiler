# Research: sources/bpf-next/arch/x86/um/stub_segv.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/stub_segv.c`
Purpose: seccomp/signal stub SIGSEGV handler that captures host fault info into shared stub data and traps back to UML control. Important symbols: `stub_segv_handler()`, `GET_FAULTINFO_FROM_MC()`, `trap_myself()`. Dependencies: shared stub page and host `ucontext_t`. Integration role: minimal trampoline from host fault to UML kernel-side recovery. Risks/study notes: placed in `.__syscall_stub` section, so section placement matters for stub mapping/execution.
