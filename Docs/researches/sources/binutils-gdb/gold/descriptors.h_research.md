# Research: sources/binutils-gdb/gold/descriptors.h

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/descriptors.h`
- Purpose: declares the centralized `Descriptors` manager and inline convenience wrappers.
- Important symbols:
  - `Descriptors::open`, `release`, `close_all`.
  - `Open_descriptor` state fields: `name`, `stack_next`, `inuse`, `is_write`, `is_on_stack`.
  - Global helpers: `open_descriptor`, `release_descriptor`, `close_all_descriptors`.
- Dependencies: `<vector>` and `gold-threads.h`.
- Integration role: provides a shared API so other code does not manage raw file-descriptor lifetimes ad hoc.
- Risks:
  - The API allows callers to retain numeric descriptors that may later become invalid unless reopened through `Descriptors::open`.
  - Locking and object lifetime are hidden behind the singleton-style global.
- Study notes: the contract around `release(permanent=false)` is the key: the descriptor must not be reused directly except by passing it back to `open`.
