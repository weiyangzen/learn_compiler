# Research: sources/binutils-gdb/gdb/gdb_buildall.sh

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gdb_buildall.sh`
- Purpose: shell script to configure and build one GDB tree with `--enable-targets=all`, then iterate through every runtime architecture reported by `set architecture` and run `maint print architecture`.
- Important symbols/configuration: options `--bfd64`, `--clean`, `-e`, `--force`, `-j`; environment locale forced to `C`; build dir `${builddir}/ALL`; configure warning options derive from `gdbopts`/`simopts`.
- Dependencies: POSIX shell, `make`, `sed`, `grep`, `tail`, `addr2line`, a buildable source tree, and an installed/just-built `gdb/gdb`.
- Integration role: maintainer/developer validation script for broad target enablement and smoke testing of per-architecture initialization.
- Risks: output parsing is text-fragile; it depends on exact `set architecture` output formatting. It assumes build artifacts and helper tools are present and that `addr2line` can symbolize the local binary. Error detection looks for `internal-error` strings and empty output only.
- Study notes: unlike `gdb_mbuild.sh`, this script builds one “all targets” binary and validates runtime target switching.
