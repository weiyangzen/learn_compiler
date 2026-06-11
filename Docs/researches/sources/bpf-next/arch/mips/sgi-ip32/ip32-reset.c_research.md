# Research: sources/bpf-next/arch/mips/sgi-ip32/ip32-reset.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-reset.c`
- Purpose: restart/halt/poweroff and panic LED behavior for IP32.
- Key symbols: `ip32_poweroff()`, `ip32_machine_restart()`, `blink_timeout()`, `ip32_prepare_poweroff()`, `panic_event()`, `ip32_reboot_setup()`.
- Dependencies/integration: restart writes `CRIME_CONTROL_HARD_RESET`; poweroff dynamically looks up `ds1685_rtc_poweroff`; panic/blink state is driven via MACE LEDs and timers; hooks are installed at `subsys_initcall`.
- Risks/study notes: if the RTC poweroff symbol cannot be found or loaded, the machine spins forever. Shutdown state is tracked in unsynchronized globals.
