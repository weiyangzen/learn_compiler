# Research: sources/binutils-gdb/gdb/guile/scm-iterator.c

Source group: `group-000314-97efac4c7947`
Grouped report: `Docs/researches/groups/group-000314-97efac4c7947_research.md`

## `sources/binutils-gdb/gdb/guile/scm-iterator.c`
- Purpose: defines a minimal generic `<gdb:iterator>` smob used to stream collections to Scheme without materializing full lists.
- Important symbols: `iterator_smob` contains iterated object, mutable progress token, and `next!` procedure; exported helpers include `make-iterator`, `iterator-object`, `iterator-progress`, `set-iterator-progress!`, `iterator-next!`, and an `end-of-iteration` marker.
- Dependencies/integration: mostly self-contained atop Guile safe-call wrappers; other bridge code, notably command completion, can accept iterators as a result form.
- Risks/study notes: end-of-iteration is convention-based rather than enforced by type, so iterator producers/consumers must agree on markers; safety primarily comes from `gdbscm_safe_call_1`, not from richer iterator protocol checks.
