# Research: sources/bpf-next/drivers/cpuidle/driver.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/driver.c`
- Purpose: cpuidle driver registration layer that manages either a single global driver or per-CPU drivers, plus broadcast-timer setup and unit normalization for state metadata.
- Important symbols/config: `cpuidle_driver_lock`; `CONFIG_CPU_IDLE_MULTIPLE_DRIVERS` switches between per-CPU `cpuidle_drivers` and single `cpuidle_curr_driver`; `__cpuidle_driver_init()` populates `bctimer`, `target_residency_ns`, and `exit_latency_ns`.
- Dependencies: cpuidle core globals, governor switching, on-each-CPU broadcast timer enable/disable, CPU masks.
- Integration role: `cpuidle_register_driver()` performs validation, attaches the driver to CPUs, enables broadcast timers if required, and optionally switches to a driver-preferred governor when no explicit governor boot param was given.
- Risks/study notes: driver init warns if exit latency exceeds target residency because other code assumes the opposite; unregister restores previous governor only if the removed driver was active; multiple-driver mode rejects overlaps in CPU ownership.
