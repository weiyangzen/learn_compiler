# Research: sources/binutils-gdb/gdbsupport/scoped_ignore_sigttou.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/scoped_ignore_sigttou.h`
Purpose: specialized RAII helper for ignoring `SIGTTOU` only when job control is active.

Key symbols: private `lazy_init<T>` union-based manual lifetime helper; `scoped_ignore_sigttou` conditionally constructs `scoped_ignore_signal<SIGTTOU, false>` based on global `job_control`.

Dependencies/integration: depends on `scoped_ignore_signal.h` and `job-control.h`.

Risks/study notes: custom lazy storage avoids optional overhead but requires careful manual ctor/dtor calls; behavior is intentionally conditional to avoid globally suppressing terminal stop semantics when job control is off.
