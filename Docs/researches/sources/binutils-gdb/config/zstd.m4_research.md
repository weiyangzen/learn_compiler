# Research: sources/binutils-gdb/config/zstd.m4

Source group: `group-000167-d49da3a65c18`
Grouped report: `Docs/researches/groups/group-000167-d49da3a65c18_research.md`

## `sources/binutils-gdb/config/zstd.m4`
Defines `AC_ZSTD`, adding `--with-zstd` with default `auto`, then using `PKG_CHECK_MODULES(ZSTD, [libzstd >= 1.4.0], ...)` to discover headers/libs and define `HAVE_ZSTD`. If the user explicitly requested `--with-zstd=yes` and pkg-config metadata is missing, it errors out. Integration-wise, this is the feature gate for zstd-compressed debug section support and depends on pkg-config plus a recent enough `libzstd`. Main risks are external tool availability (`pkg-config`), distribution metadata quality (`libzstd.pc`), and the `auto` mode silently disabling support when the dependency is absent.
