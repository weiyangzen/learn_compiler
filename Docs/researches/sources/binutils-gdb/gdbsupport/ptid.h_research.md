# Research: sources/binutils-gdb/gdbsupport/ptid.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/ptid.h`
Purpose: POD-like value type representing process/thread identity across GDB layers.

Key symbols: `ptid_t` fields `m_pid`, `m_lwp`, `m_tid`; predicates/accessors `pid`, `lwp_p`, `tid_p`, `is_pid`; matching logic `matches`; factories `make_null`, `make_minus_one`; `std::hash<ptid_t>` specialization; extern constants `null_ptid`, `minus_one_ptid`.

Dependencies/integration: used for inferior/thread identification across process/thread strata; depends on `common-types.h`.

Risks/study notes: semantics distinguish “whole process” `(pid,0,0)` from wildcard `(-1,0,0)`; hash is simple additive mixing, adequate but not robust against collisions.
