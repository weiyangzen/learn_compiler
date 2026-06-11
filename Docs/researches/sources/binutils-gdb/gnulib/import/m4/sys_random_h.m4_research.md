# Research: sources/binutils-gdb/gnulib/import/m4/sys_random_h.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/sys_random_h.m4`
Configures a gnulib override for `<sys/random.h>`. `gl_SYS_RANDOM_H` always routes through gnulib for POSIX-check support, exports `HAVE_SYS_RANDOM_H`, propagates visibility into unistd-related defaults, and prepares poisoning metadata for `getrandom`; defaults initialize `HAVE_GETRANDOM` and `REPLACE_GETRANDOM`. Study note: the wrapper exists even when the native header is present, and the include probe accounts for platforms that need extra headers before `<sys/random.h>`.
