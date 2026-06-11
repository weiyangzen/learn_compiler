# Research: sources/binutils-gdb/gdb/target/wait.h

Source group: `group-000366-61aa37a4be86`
Grouped report: `Docs/researches/groups/group-000366-61aa37a4be86_research.md`

## `sources/binutils-gdb/gdb/target/wait.h`
- Purpose: defines wait-option flags passed to `target_wait`.
- Important symbols/configuration:
  - `enum target_wait_flag { TARGET_WNOHANG = 1 }`.
  - `DEF_ENUM_FLAGS_TYPE (..., target_wait_flags)`.
- Dependencies: enum-flags utility header.
- Integration role: shared typed bitflag API for blocking vs non-blocking wait behavior.
- Risks: small file, but any new flag requires auditing stringification and logic in higher layers such as `target_options_to_string`.
- Study notes: simple header, but `TARGET_WNOHANG` is used in async/non-stop invariant checks.
