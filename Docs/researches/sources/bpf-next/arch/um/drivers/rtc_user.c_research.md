# Research: sources/bpf-next/arch/um/drivers/rtc_user.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/rtc_user.c`
Purpose: host-side RTC alarm backend.

Important symbols/configuration: in time-travel mode it uses a pipe and manual alarm writes (`uml_rtc_send_timetravel_alarm()`); otherwise it uses `timerfd_create()` plus SIGIO workaround registration. `uml_rtc_enable_alarm()` programs timerfd expiration and `uml_rtc_stop()` tears down the correct resources.

Dependencies/integration: called only from `rtc_kern.c`; uses `sigio_broken`, `add_sigio_fd`, and `ignore_sigio_fd`.

Risks/study notes: timerfd mode depends on SIGIO shims because plain timerfd readiness is not enough for UML’s IRQ model. Stop-path behavior differs by mode and must match start-path exactly.
