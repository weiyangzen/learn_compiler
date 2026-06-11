# Research: sources/binutils-gdb/gnulib/import/m4/strstr.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/strstr.m4`
Implements correctness and performance probes for `strstr`. `gl_FUNC_STRSTR_SIMPLE` can force replacement if `memchr` is replaced or if runtime tests/heuristics detect known glibc and Cygwin bugs; `gl_FUNC_STRSTR` adds a linear-time test using alarm-bounded execution and million-byte inputs. This macro is deeply cross-platform and cross-compilation-sensitive, with several guess paths, so the main study note is how gnulib encodes “known good” libc/version/architecture combinations when it cannot run tests.
