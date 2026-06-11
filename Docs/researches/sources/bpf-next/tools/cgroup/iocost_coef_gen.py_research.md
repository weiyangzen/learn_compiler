# Research: sources/bpf-next/tools/cgroup/iocost_coef_gen.py

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/cgroup/iocost_coef_gen.py`
- Purpose: destructive/non-destructive benchmark generator for `io.cost.model` coefficients using `fio`.
- Important symbols/config: CLI knobs for device/testfile selection, duration, block sizes, queue depths, jobs; helpers `dir_to_dev()`, `create_testfile()`, `run_fio()`, `restore_elevator_nomerges()`.
- Dependencies/integration: depends on external commands `findmnt`, `pv`, `dd`, `fio`, sysfs scheduler knobs, and emits a single line formatted for cgroup v2 `io.cost.model`.
- Risks/study notes: explicitly destructive on raw devices, temporarily changes scheduler/merge settings, and assumes enough privilege. Benchmark interpretation depends heavily on device saturation and current system state.
