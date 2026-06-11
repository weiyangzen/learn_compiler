# Research: sources/bcc/src/cc/file_desc.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/file_desc.h`
Purpose: small RAII wrapper for Unix file descriptors. Important behavior: copy is deleted, move transfers ownership, destructor closes `fd_`, assignment from `int` or moved `FileDesc` also closes prior state, and `dup()` explicitly duplicates the descriptor. Dependency is only `unistd.h` for `close`/`dup`. Integration role: gives other code a safe owner type without implicit shared ownership. Risk: `operator int()` is implicit and non-const/const, which is convenient but makes accidental fd extraction or API ambiguity easier.
