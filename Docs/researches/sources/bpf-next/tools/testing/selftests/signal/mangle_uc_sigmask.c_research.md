# Research: sources/bpf-next/tools/testing/selftests/signal/mangle_uc_sigmask.c

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/signal/mangle_uc_sigmask.c`
Purpose: validates the distinction between delivered vs blocked signal state and proves that mutating `ucontext_t.uc_sigmask` inside a handler persists to the thread mask after return. Important symbols: handlers `handler_usr`, `handler_segv`, `handler_verify_ucontext`, global recursion counter `cnt`, and kselftest result calls. Dependencies/integration: depends on POSIX signal/ucontext behavior and kselftest TAP helpers. Risks: semantic test rather than timing test, but still sensitive to signal semantics and standard-signal coalescing; comments document the expected model precisely. Study notes: the most important observation is that `uc_sigmask` reflects interrupted context, not temporary handler masking, yet writes back into `current->blocked` on return.
