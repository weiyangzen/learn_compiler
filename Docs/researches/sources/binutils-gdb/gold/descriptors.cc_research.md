# Research: sources/binutils-gdb/gold/descriptors.cc

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/descriptors.cc`
- Purpose: implements centralized file-descriptor pooling/reuse and pressure handling for gold.
- Important symbols:
  - `Descriptors::open(...)`: lazily initializes locking, reuses released descriptors when possible, opens new ones otherwise, enforces binary and close-on-exec flags, and reacts to fd exhaustion.
  - `release(...)`: either closes permanently or marks descriptors reusable by pushing read-only ones onto a stack.
  - `close_some_descriptor(...)`: closes one available released read descriptor; policy is MRU-like, not LRU.
  - `close_all()`: closes all released read descriptors.
  - Global `Descriptors descriptors;`.
- Dependencies: POSIX file APIs, `debug.h`, `parameters.h`, `options.h`, `gold-threads.h`, `binary-io.h`, and translation/diagnostic helpers.
- Integration role: shared infrastructure for file I/O across gold, avoiding excessive open FDs and supporting threaded use once options are initialized.
- Risks:
  - `Open_descriptor::name` must point to permanent storage; the code stores raw `const char*`.
  - The close policy intentionally prefers recently released descriptors, which matches expected linker access patterns but is non-obvious.
  - State/diagnostics after `release()` are slightly tricky because `pod->name` may be nulled before the debug log.
  - Behavior changes under `DEBUG_FILES`: the descriptor limit is forced low to stress reuse/closure paths.
- Study notes: this is resource-management infrastructure, not just a wrapper around `open(2)`; the reuse contract in the header matters.
