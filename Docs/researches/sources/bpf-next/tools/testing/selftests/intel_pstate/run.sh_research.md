# Research: sources/bpf-next/tools/testing/selftests/intel_pstate/run.sh

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/intel_pstate/run.sh`
- Purpose: end-to-end `intel_pstate` validation loop that steps maximum allowed frequency from turbo down to minimum, runs load on all CPUs, captures observed MHz/MSR state, and prints a summary table.
- Important symbols/config: `EVALUATE_ONLY`, `ksft_skip`, root/x86/cpupower preflight checks, `run_test()` which spawns `./aperf` across CPUs, waits 5 seconds, stores `/proc/cpuinfo` MHz lines plus `./msr 0` and `max_perf_pct` into `/tmp/result.*`.
- Frequency setup: marketing, minimum, and maximum frequencies are parsed from `/proc/cpuinfo` and `cpupower frequency-info -l`; the main loop uses `cpupower frequency-set -g powersave --max=${freq}MHz`.
- Output stage: reconstructs a 5-column table (`Target`, `Actual`, `Difference`, `MSR(0x199)`, `max_perf_pct`) by re-reading the temporary result files and printing with `pr -aTt -5`.
- Dependencies: root privileges unless `EVALUATE_ONLY=1`, `cpupower`, compiled `aperf` and `msr`, `/sys/devices/system/cpu/intel_pstate/max_perf_pct`, and a working Intel x86 `intel_pstate` environment.
- Integration role: this is the public selftest entry point registered by the makefile; the C helpers are private instrumentation utilities.
- Risks: uses fixed `/tmp/result.*` paths, backticks, and many unquoted variables; assumes English/expected output formats from `cpupower` and `/proc/cpuinfo`; chooses the highest unique MHz if multiple are observed, which can hide per-core divergence unless the temp files are inspected manually.
