# Research: sources/bpf-next/kernel/reboot.c

Source group: `group-003930-241651623231`
Grouped report: `Docs/researches/groups/group-003930-241651623231_research.md`

## `sources/bpf-next/kernel/reboot.c`
- Purpose: Implements kernel reboot, halt, and power-off orchestration, including syscall handling, notifier chains, sys-off handler registration, orderly reboot/poweroff via usermode helpers, ctrl-alt-del behavior, and hardware-protection-triggered shutdown/reboot escalation.
- Important symbols/configuration: Global reboot state includes `reboot_mode`, `panic_reboot_mode`, `reboot_type`, `reboot_force`, `reboot_cpu`, `reboot_default`, `C_A_D`, `poweroff_fallback_to_halt`, and `hw_protection_action`. Main entry points are `kernel_restart()`, `kernel_halt()`, `kernel_power_off()`, `emergency_restart()`, `SYSCALL_DEFINE4(reboot, ...)`, `orderly_reboot()`, `orderly_poweroff()`, and `__hw_protection_trigger()`. Extensibility centers on `register_reboot_notifier()`, `register_restart_handler()`, and the newer `register_sys_off_handler()` / `devm_register_sys_off_handler()`.
- Dependencies: Uses blocking and atomic notifier chains, syscore/device shutdown, CPU hotplug disable and affinity migration, usermode helper execution, workqueues/delayed work, sysfs/sysctl plumbing, PID namespace reboot handling, and arch hooks like `machine_restart()` / `machine_power_off()`.
- Integration role: This is the generic kernel-side shutdown/restart coordinator. Architectures provide final machine hooks, drivers/platform code register restart or power-off handlers, and userspace-triggered or internal emergencies funnel through these common sequences.
- Risks: The file mixes normal orderly paths, emergency paths, and handler-registration infrastructure. Ordering matters: notifier calls, helper disablement, device shutdown, CPU migration, and syscore shutdown must happen before arch handoff. `do_kernel_power_off()` temporarily installs a legacy sys-off handler around `pm_power_off`, which is transitional code and a likely future cleanup target.
- Study notes: Separate the file into three layers when reading: lifecycle entry points (`kernel_*`), extensibility APIs (reboot/restart/sys-off registration), and fallback/emergency helpers (`orderly_*`, hw-protection, ctrl-alt-del). The syscall switch is a compact map of externally visible behavior.
