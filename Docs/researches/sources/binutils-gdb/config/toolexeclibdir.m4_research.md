# Research: sources/binutils-gdb/config/toolexeclibdir.m4

Source group: `group-000167-d49da3a65c18`
Grouped report: `Docs/researches/groups/group-000167-d49da3a65c18_research.md`

## `sources/binutils-gdb/config/toolexeclibdir.m4`
Defines `GCC_WITH_TOOLEXECLIBDIR`, adding `--with-toolexeclibdir=DIR` and normalizing trailing slashes except for root `/`. Its role is small but important for install layout: it lets cross-compiler builds redirect where tool-executed libraries are installed. Dependencies are limited to `AC_ARG_WITH` and shell case handling. Study note: this macro is purely about path policy, so any downstream meaning comes from where `with_toolexeclibdir` is later consumed.
