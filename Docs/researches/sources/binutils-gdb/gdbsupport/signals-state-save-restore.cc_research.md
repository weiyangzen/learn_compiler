# Research: sources/binutils-gdb/gdbsupport/signals-state-save-restore.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/signals-state-save-restore.cc`
Purpose: capture and later restore inherited process signal dispositions and masks.

Key symbols: static `original_signal_actions[NSIG]`, `original_signal_mask`; `save_original_signals_state(bool quiet)`, `restore_original_signals_state()`.

Dependencies/integration: requires `HAVE_SIGACTION`; uses `gdb_sigmask`, `sigaction`, `strsignal`, `perror_with_name`, raw `fprintf(stderr, ...)` during early startup.

Risks/study notes: warns if custom handlers were already installed before GDB captured baseline state, because spawned inferiors may not inherit original environment semantics correctly.
