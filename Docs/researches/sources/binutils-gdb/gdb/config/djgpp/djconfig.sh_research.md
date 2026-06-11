# Research: sources/binutils-gdb/gdb/config/djgpp/djconfig.sh

Source group: `group-000291-debb4a167d91`
Grouped report: `Docs/researches/groups/group-000291-debb4a167d91_research.md`

## `sources/binutils-gdb/gdb/config/djgpp/djconfig.sh`
Purpose: wrapper around top-level `configure` that rewrites source/build scripts and sets environment for building GDB under DJGPP.

Important symbols/configuration:
- Requires explicit `srcdir` as first argument.
- Verifies unpacking by checking sentinel files like `bfd/ChangeLog.0203`, `gdb/ChangeLog.002`, `readline/config.h-in`.
- Uses `config.sed` to rewrite every relevant `configure` script under the source tree.
- Exports DJGPP-specific tool settings: `CONFIG_SHELL`, `CC=gcc`, `CXX=gpp`, `PATH_SEPARATOR=';'`, `am_cv_exeext=.exe`, `lt_cv_sys_max_cmd_len=12288`, `DEPDIR=_deps`.
- Forces DOS text formatting for `ltmain.sh` via `utod`.
- Runs `configure` with `--disable-shared --disable-nls`.

Dependencies and integration:
- Depends on DJGPP environment variables/filesystem conventions, `/dev/env/DJDIR/bin/find`, `update`, `utod`, bash `.exe`.
- Consumes `config/djgpp/config.sed`.

Integration role:
- Main orchestration script that makes upstream GDB’s autoconf build usable on DOS.

Risks:
- Strong assumptions about DJGPP tooling layout and historical filename mangling.
- Unquoted variables/path handling can break in unusual directories.
- Build system rewriting is invasive and may drift from newer autoconf output.

Study notes:
- The script mixes source-tree repair, environment bootstrapping, and actual configure invocation; it is both a compatibility patcher and a launcher.
