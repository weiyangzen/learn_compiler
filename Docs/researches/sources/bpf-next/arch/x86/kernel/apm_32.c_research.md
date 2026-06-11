# Research: sources/bpf-next/arch/x86/kernel/apm_32.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/apm_32.c`
- Purpose: legacy 32-bit APM BIOS driver providing BIOS call wrappers, suspend/standby/poweroff handling, `/proc/apm`, `/dev/apm_bios`, and optional APM-based cpuidle integration.
- Important symbols/configuration: `struct apm_user`, `apm_bios_call`, `apm_bios_call_simple()`, `apm_get_event()`, `set_system_power_state()`, `apm_do_idle()/apm_do_busy()`, `apm_power_off()`, `apm_mainloop()`, `kapmd_task`, boot/module params such as `debug`, `power_off`, `smp`, `allow_ints`, `broken_psr`, `realmode_power_off`, `idle_threshold`, `idle_period`, `bounce_interval`.
- Dependencies: `apm_info` firmware descriptor from `asm/apm.h`, GDT manipulation, inline asm BIOS trampolines, CPU0 execution via `work_on_cpu()`, cpuidle, syscore suspend/resume, procfs, miscdevice, DMI quirk table, and ACPI disable state.
- Integration role: centralizes all APM BIOS interactions onto CPU0, mediates userland suspend/standby acknowledgement queues, installs `pm_power_off`, optionally hooks console blanking, and exposes power status/events to userspace.
- Risks: explicitly not SMP-safe unless forced; firmware-facing code disables/enables interrupts and rewrites GDT descriptors; many machine-specific DMI quirks alter behavior; event queue overflow is handled only by dropping oldest events; suspend policy is shared mutable state across kernel thread and file ops.
- Study notes: the safest reading path is `apm_init()` → `apm()` → `apm_mainloop()`/`check_events()`, then separately inspect BIOS call plumbing in `__apm_bios_call*()` and user API handling in `do_read()/do_ioctl()/do_open()/do_release()`.
