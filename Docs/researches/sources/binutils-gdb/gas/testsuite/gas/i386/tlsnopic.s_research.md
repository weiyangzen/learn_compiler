# Research: sources/binutils-gdb/gas/testsuite/gas/i386/tlsnopic.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/tlsnopic.s`
No-PIC main-binary TLS access using `%gs:0`, `@GOTTPOFF`, `@TPOFF`, `@NTPOFF`, and `@INDNTPOFF`; symbols include hidden `baz`/`var2`; role is local-exec and initial-exec sequence coverage; risk is ABI dependence on `%gs` and startup-TLS assumptions.
