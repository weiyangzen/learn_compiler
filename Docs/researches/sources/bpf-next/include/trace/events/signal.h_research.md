# Research: sources/bpf-next/include/trace/events/signal.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/signal.h`
- Purpose: traces signal generation and actual delivery, including synthesized siginfo handling for special kernel send paths.
- Important symbols/configuration: `TP_STORE_SIGINFO` normalizes `SEND_SIG_NOINFO` and `SEND_SIG_PRIV`; local enum values such as `TRACE_SIGNAL_DELIVERED` and `TRACE_SIGNAL_IGNORED` document generation outcomes; `signal_generate` and `signal_deliver` record signal number, `si_errno`, `si_code`, target/delivery metadata, and handler flags.
- Dependencies/integration/risk/study notes: depends on kernel signal/task structures and assumes callers may pass sentinel non-pointer values instead of real siginfo. Study note: generation and delivery are intentionally not one-to-one, which the comments call out explicitly.
