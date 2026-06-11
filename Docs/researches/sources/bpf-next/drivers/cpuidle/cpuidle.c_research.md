# Research: sources/bpf-next/drivers/cpuidle/cpuidle.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle.c`
- Purpose: Core cpuidle runtime: state entry, deepest-state search, suspend-to-idle entry, device registration lifecycle, stats accounting, global enable/disable, and coupling to governors.
- Important symbols/config: per-CPU `cpuidle_devices`/`cpuidle_dev`; `off` and `initialized` gate availability; `find_deepest_state()` backs governor override and s2idle selection; `cpuidle_enter_state()` handles timer broadcast, MM/TLB handling, RCU-idle annotations, tracing, residency/miss counters.
- Dependencies: scheduler idle state tracking, tick/broadcast framework, tracing, PM QoS via governors, cpuidle sysfs/governor/driver helpers, optional coupled-idle support, `CONFIG_SUSPEND`.
- Integration role: this is the central glue every cpuidle driver/governor uses. `cpuidle_register()` registers a driver then per-CPU devices; `cpuidle_enter()` dispatches either normal or coupled entry; `cpuidle_install_idle_handler()` flips the global idle-loop readiness bit.
- Risks/study notes: driver `enter()` callbacks must obey IRQ/RCU contracts described in comments; broadcast fallback can demote a timer-stopping state at runtime; registration/unregistration path carefully orders sysfs, governor enable/disable, and RCU synchronization to avoid dangling state pointers.
