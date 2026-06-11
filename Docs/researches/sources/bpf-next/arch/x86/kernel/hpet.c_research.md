# Research: sources/bpf-next/arch/x86/kernel/hpet.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/hpet.c`
- Purpose: HPET discovery, validation, clocksource/clockevent registration, MSI-backed per-CPU timers, `/dev/hpet` channel reservation, suspend/resume handling, and optional RTC emulation.
- Important state: global `hpet_address`, `hpet_blockid`, `hpet_msi_disable`, `hpet_virt_address`, `hpet_base` (channels/modes), `hpet_freq`, `hpet_legacy_int_enabled`, and boot params `boot_hpet_disable` / `hpet_force_user` / `hpet_verbose`.
- Bringup flow: `hpet_enable()` maps registers, validates config/counter/period, sanitizes global and per-channel config, registers `clocksource_hpet`, and if legacy routing exists installs a global clockevent on channel 0. `hpet_late_init()` later reserves `/dev/hpet` timers and MSI clockevents and registers CPU hotplug callbacks.
- MSI integration: on x86 local APIC systems it creates an MSI irqdomain, allocates interrupt vectors per channel, sets up `request_irq()` handlers, and uses per-CPU `cpu_hpet_channel` bookkeeping to provide per-CPU clockevents.
- RTC emulation: if enabled, channel 1 emulates RTC update/alarm/periodic interrupts using HPET oneshot programming, `mc146818_get_time()`, and a registered `rtc_irq_handler`.
- Heuristics/risks: contains several platform workarounds, including broken config-register readiness, non-counting HPET detection, and Intel PC10 force-disable because HPET stops in deep package C-states. Comments explicitly describe legacy periodic-mode oddities and chipset bugs.
- Study note: this file mixes clocksource, clockevent, MSI, legacy IRQ, and RTC-emulation concerns; the `mode` field in `struct hpet_channel` is the main ownership classifier.
