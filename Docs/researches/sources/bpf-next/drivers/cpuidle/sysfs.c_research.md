# Research: sources/bpf-next/drivers/cpuidle/sysfs.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/sysfs.c`
- Purpose: Exposes cpuidle global, per-device, per-state, optional s2idle, and optional per-driver sysfs interfaces.
- Important symbols/config: global attrs `available_governors`, `current_driver`, `current_governor`; per-state attrs include latency, residency, usage, rejected, time, disable, above/below, default status; `store_state_disable()` toggles user disable bits under `CAP_SYS_ADMIN`.
- Dependencies: cpuidle core/device lists, kobject/sysfs infrastructure, optional `CONFIG_SUSPEND` and `CONFIG_CPU_IDLE_MULTIPLE_DRIVERS`.
- Integration role: registration paths in `cpuidle.c` call `cpuidle_add_sysfs()` and `cpuidle_add_device_sysfs()` to make cpuidle tunable and observable from userspace.
- Risks/study notes: kobject lifetime is managed via completions on release callbacks; state disable writes reset `dev->poll_limit_ns`, which affects governors relying on cached polling thresholds; `show_current_driver()` takes `cpuidle_driver_lock` then calls `cpuidle_get_driver()`, whose `get_cpu()/put_cpu()` behavior is worth checking if lock ordering is audited.
