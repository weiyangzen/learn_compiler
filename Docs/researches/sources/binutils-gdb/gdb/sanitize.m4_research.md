# Research: sources/binutils-gdb/gdb/sanitize.m4

Source group: `group-000352-56abfb9a5d5b`
Grouped report: `Docs/researches/groups/group-000352-56abfb9a5d5b_research.md`

## `sources/binutils-gdb/gdb/sanitize.m4`
- Purpose: autoconf macro that enables UBSan for GDB builds when requested.
- Important symbols/configuration:
  - Defines `AM_GDB_UBSAN`.
  - Adds `--enable-ubsan` configure option with `auto/yes/no`.
  - In `auto` mode, UBSan only becomes enabled when `$development` is true.
  - Performs a C++ link test with `-fsanitize=undefined -fno-sanitize-recover=undefined`; on success it appends sanitizer flags to `WARN_CFLAGS` and `CONFIG_LDFLAGS`.
- Dependencies and integration role:
  - Uses standard autoconf primitives: `AC_ARG_ENABLE`, `AC_LANG_PUSH/POP`, `AC_LINK_IFELSE`, `AC_MSG_CHECKING/RESULT`.
  - Integrates at configure-time only; no runtime code dependency.
  - The link test explicitly guards against a compiler installation that accepts the flag but lacks `libubsan`.
- Risks and study notes:
  - This macro only probes the C++ toolchain, which is appropriate for GDB but means sanitizer readiness is defined through that path.
  - It mutates shared warning/link flag variables, so ordering with other configure macros matters.
  - Recovery is disabled, making UBSan failures fatal; useful for development, but not a soft diagnostic mode.
