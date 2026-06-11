# Research: sources/binutils-gdb/gprof/configure.ac

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/configure.ac`
Purpose: Autoconf entrypoint for `gprof`; derives package version from `../bfd/version.m4`, generates `gconfig.h`, and wires automake/libtool/gettext/test conditionals.

Important configuration: probes `sys/time.h`, `sys/gmon_out.h`, `setitimer`, `fabs` in `-lm`, and a specific `getopt` prototype shape (`HAVE_DECL_GETOPT`). `NATIVE` is enabled only when host==target and a locally built `tst-gmon` produces `gmon.out`, which directly gates testsuite coverage.

Dependencies/integration: reuses BFD-side macros (`ACX_LARGEFILE`, `AM_BINUTILS_WARNINGS`, gettext sister dir, GNU make jobserver). Outputs `Makefile`, `testsuite/Makefile`, and `po/Makefile.in`.

Risks/study notes: test enablement is runtime-sensitive and compiler-flag-sensitive (`-pg -fno-omit-frame-pointer`), so CI behavior depends on profiling support, not just build success.
