# Research: sources/binutils-gdb/gdbsupport/common-exceptions.h

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbsupport/common-exceptions.h`
- Purpose: shared exception types, reason/error enums, SJLJ macros, and throw APIs.
- Important symbols: `return_reason`, `return_mask`, `errors`, `gdb_exception`, shim types `gdb_exception_error/quit/forced_quit`, `gdb_quit_bad_alloc`, `TRY_SJLJ`/`CATCH_SJLJ`/`END_CATCH_SJLJ`.
- Dependencies: `<setjmp.h>`, `<memory>`, `<string>`, `underlying.h`, formatting hook `vformat_exception`.
- Integration role: defines the project-wide exception ABI and the contract client code catches against.
- Risks/study notes: `gdb_exception::what()` dereferences `message`, so callers must respect construction patterns; `TRY_SJLJ` macros are intentionally specialized for non-exception-safe third-party boundaries.
