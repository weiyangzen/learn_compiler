# Research: sources/bpf-next/tools/testing/selftests/timers/freq-step.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/freq-step.c`
Purpose: quantifies system response to adjtimex frequency steps by regressing offsets between `CLOCK_MONOTONIC` and `CLOCK_MONOTONIC_RAW`. Important symbols are `struct sample`, `get_sample()`, `reset_ntp_error()`, `set_frequency()`, `regress()`, and pass thresholds `MAX_PRECISION`, `MAX_FREQ_ERROR`, `MAX_STDDEV`. Integration role: statistical stability/settling-time test rather than a simple API smoke check. Risks/study notes: destructive and sensitive to ambient jitter; uses random timing between samples, which improves realism but can complicate reproducibility.
