# Research: sources/binutils-gdb/binutils/bin2c.c

Source group: `group-000154-aadc342d3636`
Grouped report: `Docs/researches/groups/group-000154-aadc342d3636_research.md`

## `sources/binutils-gdb/binutils/bin2c.c`
- Purpose: tiny host tool that converts stdin bytes to comma-separated `0xNN` C initializer text, 16 bytes per line.
- Important symbols/configuration: `SET_BINARY(fileno(stdin))` from `binary-io.h`, simple help detection on `-h`/`--h`, and one-byte streaming loop.
- Dependencies: standard I/O plus `binary-io.h` for Windows-safe binary stdin handling.
- Integration role: built with `CC_FOR_BUILD`; used by build-time generation workflows rather than installed end-user tooling.
- Risks/study notes: intentionally simple; it always writes to stdout and accepts no filenames, so callers must manage redirection. The usage check requires exactly `argc == 1`, which is stricter than many Unix filters.
