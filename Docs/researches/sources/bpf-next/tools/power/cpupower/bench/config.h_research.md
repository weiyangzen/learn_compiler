# Research: sources/bpf-next/tools/power/cpupower/bench/config.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bench/config.h`
Purpose: constants and debug helpers for `cpufreq-bench`.

Important symbols/configuration: `GAUGECOUNT` seeds calibration; `SCHEDULER` defaults to `SCHED_OTHER`; `PRIORITY_*` derive from scheduler limits; `dprintf` becomes `printf` only under `DEBUG`.

Dependencies: scheduler macros/functions from system headers indirectly used by consumers.

Integration role: central compile-time tuning shared across benchmark modules.

Risks/study notes: `PRIORITY_HIGH/LOW` are evaluated macros, not constants; the debug macro name collides conceptually with POSIX `dprintf`.
