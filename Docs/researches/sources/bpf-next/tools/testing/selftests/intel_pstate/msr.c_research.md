# Research: sources/bpf-next/tools/testing/selftests/intel_pstate/msr.c

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/intel_pstate/msr.c`
- Purpose: tiny helper that reads MSR `0x199` (`MSR_IA32_PERF_CTL`) for one CPU and prints it.
- Important symbols: single `main()` parsing the CPU number, opening `/dev/cpu/<n>/msr`, calling `pread()`, and printing `msr 0x199: ...`.
- Dependencies: standard POSIX file APIs; unlike `aperf.c`, it does not use `kselftest.h`.
- Integration role: `run.sh` appends this output to each `/tmp/result.<freq>` file so requested pstate state can be compared with observed frequency.
- Risks: open failure is treated as generic failure rather than kselftest skip; `pread()` return value is unchecked; no CPU affinity is set, though this helper only reads one MSR and exits.
