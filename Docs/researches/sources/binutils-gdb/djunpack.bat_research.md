# Research: sources/binutils-gdb/djunpack.bat

Source group: `group-000168-c278e6d0c953`
Grouped report: `Docs/researches/groups/group-000168-c278e6d0c953_research.md`

## `sources/binutils-gdb/djunpack.bat`
- Purpose: DOS batch helper for unpacking a GDB release tarball while renaming files that conflict with DOS filename restrictions.
- Important symbols/configuration: hardcoded `GDBVER=gdb-5.0`, use of `djtar` with `fnchange.lst`, `sed` substitution of `@V@`, and a `command.com /e:4096` re-exec path for larger environment space.
- Dependencies: DOS shell, `djtar`, `sed`, and CRLF line endings. It expects the archive to contain `%GDBVER%/gdb/config/djgpp/fnchange.lst`.
- Integration role: distribution-era compatibility tooling for DJGPP/DOS users, translating the upstream archive into a DOS-friendly extracted tree.
- Risks: version string must be manually updated per release; failure detection is primitive; assumes backslash path syntax and DOS copy behavior around empty files.
- Study notes: this is legacy packaging glue, not build logic. The rename list in `fnchange.lst` is the important external control point.
