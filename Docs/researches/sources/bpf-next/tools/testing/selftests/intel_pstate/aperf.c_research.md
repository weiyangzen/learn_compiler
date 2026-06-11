# Research: sources/bpf-next/tools/testing/selftests/intel_pstate/aperf.c

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/intel_pstate/aperf.c`
- Purpose: pin execution to one CPU, run a synthetic floating-point workload, and estimate effective frequency from TSC/APERF/MPERF deltas read from MSRs.
- Important symbols: `usage()`, `main()`, CPU affinity setup via `sched_setaffinity()`, MSR reads from `/dev/cpu/<n>/msr` at `0x10`, `0xe7`, and `0xe8`, and final `runTime`/`freq` printing.
- Dependencies: libc/POSIX APIs, `sqrt()` from `libm`, and `kselftest.h` for `KSFT_SKIP` when the MSR device is unavailable.
- Integration role: launched by `run.sh` in the background on each CPU to create load while the shell script samples observed frequencies and pstate state.
- Risks: ignores `pread()` return values; the hot loop’s `sqrt(i)` result is unused, so workload robustness depends on compiler behavior; `sizeof(old_mperf)`/`sizeof(old_aperf)` arguments are swapped in two `pread()` calls but harmless because the types match.
- Study notes: the output format is intentionally simple because `run.sh` parses it indirectly via `/proc/cpuinfo`, not by consuming this program’s `freq` line.
