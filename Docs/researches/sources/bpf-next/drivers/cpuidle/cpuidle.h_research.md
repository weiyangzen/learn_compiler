# Research: sources/bpf-next/drivers/cpuidle/cpuidle.h

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle.h`
- Purpose: Internal cpuidle subsystem header exposing shared globals, sysfs helpers, governor switching, idle-loop hooks, and coupled-idle abstractions.
- Important symbols/config: externs for `cpuidle_curr_governor`, `cpuidle_prev_governor`, `cpuidle_detected_devices`, `cpuidle_lock`, `cpuidle_driver_lock`; coupled-idle APIs are real only under `CONFIG_ARCH_NEEDS_CPU_IDLE_COUPLED`.
- Dependencies: used across core, driver registration, governor, and sysfs implementation files.
- Integration role: defines the internal contract between cpuidle core pieces without exposing it publicly.
- Risks/study notes: the coupled-idle stubbed helpers return safe defaults, so call sites can compile unconditionally; this file is interface-only and carries no policy.
