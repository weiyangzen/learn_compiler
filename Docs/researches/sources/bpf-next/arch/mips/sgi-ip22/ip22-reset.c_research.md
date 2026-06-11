# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-reset.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-reset.c`
- Purpose: front-panel power-button handling, restart/halt/poweroff hooks, panic blinking, and shutdown grace-period timers.
- Key symbols: `sgi_machine_power_off()`, `sgi_machine_restart()`, `sgi_machine_halt()`, timers `power_timer`, `blink_timer`, `debounce_timer`, `panel_int()`, `panic_event()`, `reboot_setup()`.
- Dependencies/integration: uses RTC watchdog/alarm registers in `hpc3c0`, IOC panel/reset registers, SGINT power IRQ status, CAD signaling via `kill_cad_pid()`, and panic notifier registration.
- Risks/study notes: state is tracked in simple globals (`machine_state`) with timer/IRQ interaction. FullHouse vs Guiness panel semantics differ and the code notes at least one TODO in blink handling.
