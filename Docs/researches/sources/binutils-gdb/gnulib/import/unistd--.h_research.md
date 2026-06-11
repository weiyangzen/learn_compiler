# Research: sources/binutils-gdb/gnulib/import/unistd--.h

Source group: `group-000427-d99e967463ee`
Grouped report: `Docs/researches/groups/group-000427-d99e967463ee_research.md`

## `sources/binutils-gdb/gnulib/import/unistd--.h`
- Purpose: convenience wrapper that includes `<unistd.h>` and immediately remaps selected APIs to “safer” wrappers.
- Important symbols/configuration: `dup -> dup_safer`, `pipe -> pipe_safer`, optionally `pipe2 -> pipe2_safer`.
- Dependencies/integration: depends on `"unistd-safer.h"` declarations and whatever implementation exists elsewhere.
- Risks/study notes: macro substitution changes source-level behavior globally after inclusion; code taking function addresses or relying on raw names can be affected.
