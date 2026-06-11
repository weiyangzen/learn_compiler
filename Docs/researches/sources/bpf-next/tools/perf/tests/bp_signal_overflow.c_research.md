# Research: sources/bpf-next/tools/perf/tests/bp_signal_overflow.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/bp_signal_overflow.c`
- Purpose: verifies sampled breakpoint overflow signaling at a configured `sample_period`.
- Important symbols/config: `EXECUTIONS`, `THRESHOLD`, `sig_handler()` overflow counter, and `bp_count()` for final event count readback.
- Dependencies/integration: opens one breakpoint on `test_function`, configures SIGIO delivery, runs the function many times, then checks both raw execution count and overflow count.
- Risks/study notes: success depends on timely signal delivery and on the event counting semantics matching `EXECUTIONS / THRESHOLD` exactly; this is a narrower variant of `bp_signal.c`.
