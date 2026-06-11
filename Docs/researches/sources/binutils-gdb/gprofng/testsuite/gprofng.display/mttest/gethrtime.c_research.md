# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/gethrtime.c

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/gethrtime.c`
- Purpose: portable-ish Linux timer utility implementation used by tests and JNI code to obtain monotonic and CPU-time clocks.
- Important symbols/config: `get_clock_rate`, `get_ncpus`, `gethrpxtime`, `gethrustime`, `gethrvtime`, `gethrtime`, plus underscore-suffixed wrappers for Fortran; architecture branches for SPARC/AArch64/Intel.
- Dependencies: POSIX clocks, `/proc/cpuinfo`, `times`, `getrusage`, `sysconf`.
- Integration role: provides the high-resolution timing primitives that `jsynprog` and potentially other display tests rely on for stable duration-controlled loops and CPU-time accounting.
- Risks: `/proc/cpuinfo` parsing is architecture-specific and incomplete (`Aarch64` gets neither special parsing nor explicit fallback beyond default 1000 MHz); return units vary by function and require caller discipline; globals `clock_rate`/`ncpus` are lazily initialized without locking.
- Study notes: `gethrtime()` prefers `CLOCK_MONOTONIC_RAW` when available; `gethrvtime()` is thread CPU time via `CLOCK_THREAD_CPUTIME_ID`, which matches its use for per-phase CPU accounting in Java tests.
