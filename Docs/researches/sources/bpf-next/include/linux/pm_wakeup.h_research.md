# Research: sources/bpf-next/include/linux/pm_wakeup.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pm_wakeup.h`
Defines wakeup-source accounting and device wakeup capability helpers. Key pieces are `struct wakeup_source`, `device_can/may_wakeup()`, wakeup-path markers, wakeup source registration, stay-awake/relax/event APIs, and `device_init_wakeup()`/`devm_device_init_wakeup()`. It depends on `struct device` power fields and `CONFIG_PM_SLEEP`; integration is with system suspend, sysfs-visible wakeup stats, wake IRQs, and autosleep inhibition. Risks center on configuration-dependent semantics (`should_wakeup` vs `wakeup` object), the header’s requirement to be included via `device.h`, and correctly pairing wakeup source activation/deactivation to avoid false suspend blockers.
