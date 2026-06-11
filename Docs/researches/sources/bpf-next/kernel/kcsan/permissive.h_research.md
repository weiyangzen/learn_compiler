# Research: sources/bpf-next/kernel/kcsan/permissive.h

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcsan/permissive.h`
- Purpose: optional policy layer for suppressing classes of benign-or-too-common races when `CONFIG_KCSAN_PERMISSIVE` is enabled.
- Important symbols/configuration: `kcsan_ignore_address()` currently suppresses races on `current->flags`; `kcsan_ignore_data_race()` suppresses certain plain-read cases where only one non-boolean bit changes.
- Dependencies: scheduler current task, bit-count helper `hweight64()`.
- Integration role: called from core runtime to downgrade reporting strictness without complicating the fast-path logic too much.
- Risks: by design this can hide real bugs. The comments explicitly frame these as pragmatic filters, not proofs of safety.
- Study notes: the boolean exception (`diff == 1` with one value zero) is important; those races are kept visible because they often imply ordering bugs.
