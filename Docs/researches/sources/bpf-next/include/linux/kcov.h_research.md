# Research: sources/bpf-next/include/linux/kcov.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kcov.h`
- Purpose: KCOV coverage-collection interface for per-task and remote coverage, plus sanitizer trace entrypoints.
- Important symbols/config:
  - modes: `enum kcov_mode` with `TRACE_PC`, `TRACE_CMP`, `REMOTE`.
  - context-switch helpers: `kcov_prepare_switch()`, `kcov_finish_switch()`.
  - remote APIs: `kcov_remote_start/stop()`, subsystem convenience helpers.
  - sanitizer hooks: `__sanitizer_cov_trace_pc`, `__sanitizer_cov_trace_cmp*`, `__sanitizer_cov_trace_switch`.
- Dependencies: scheduler/task state, interrupt-context queries, UAPI KCOV definitions, `CONFIG_KCOV`.
- Integration role: used by fuzzing/instrumentation infrastructure and subsystems that want remote coverage attribution.
- Risks:
  - remote coverage nesting is explicitly incomplete; softirq-specific wrappers are a workaround.
  - task switch helpers mutate `task_struct` KCOV mode flags and must be used consistently by scheduler paths.
- Study notes: `kcov_u64` is width-normalized so instrumentation prototypes stay correct on 32-bit kernels.
