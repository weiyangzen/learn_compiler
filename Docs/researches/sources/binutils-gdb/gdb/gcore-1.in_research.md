# Research: sources/binutils-gdb/gdb/gcore-1.in

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gcore-1.in`
- Purpose: installed `gcore` shell wrapper that launches GDB in batch mode, attaches to one or more PIDs, and runs the `gcore` command.
- Important symbols/configuration: template vars `@PKGVERSION@`, `@VERSION@`, `@GDB_TRANSFORM_NAME@`; options `-a`, `-o`, `-g`, `-d`, help/version flags. On Linux, `-a` toggles `set use-coredump-filter off` and `set dump-excluded-mappings on`.
- Dependencies: shell utilities (`uname`, `dirname`, `basename`, `which`), filesystem checks, and an installed GDB binary.
- Integration role: front-end CLI around the in-process `gcore` command from GDB. It also disables debuginfod and pagination for deterministic batch behavior.
- Risks: path resolution depends on `which` and shell invocation mode; `which` is not universally robust. It breaks on first failed PID and only checks readability of the output file. Quoting is generally careful, but the script assumes a POSIX shell environment and specific GDB commands.
- Study notes: useful when tracing user-facing `gcore` behavior; the actual core-writing logic is in `gcore.c` and `gcore-elf.c`.
