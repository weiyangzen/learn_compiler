# Research: sources/binutils-gdb/gdbsupport/scoped_ignore_signal.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/scoped_ignore_signal.h`
Purpose: RAII signal blocker/ignorer for a specific signal, optionally consuming a pending instance on scope exit.

Key symbols: template `scoped_ignore_signal<Sig, ConsumePending>`, `scoped_ignore_signal_nop`, alias `scoped_ignore_sigpipe`.

Dependencies/integration: prefers per-thread blocking with `sigprocmask`; falls back to process-wide `signal(SIG_IGN)` where unavailable.

Risks/study notes: semantics differ sharply between block-mask and disposition fallback; `ConsumePending` exists to handle signals like `SIGPIPE` correctly without unintentionally eating process-wide signals like `SIGTTOU`.
