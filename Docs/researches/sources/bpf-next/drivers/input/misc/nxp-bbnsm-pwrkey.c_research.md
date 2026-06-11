# Research: sources/bpf-next/drivers/input/misc/nxp-bbnsm-pwrkey.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/nxp-bbnsm-pwrkey.c`
- Purpose: Power-key driver for NXP BBNSM block, using a syscon regmap plus an IRQ and timer-based release polling to expose `KEY_POWER`-style events.
- Important symbols/config: BBNSM register offsets and event bits, timer-driven `bbnsm_pwrkey_check_for_events()`, suspended-state flag, and wake integration through `pm_wakeup_event`/`dev_pm_set_wake_irq`.
- Dependencies: Syscon regmap from parent DT node, timer API, input core, platform IRQs, wake IRQ helpers.
- Integration role: `probe()` obtains the parent syscon regmap, configures BBNSM control/event registers, sets up the debounce/repeat timer, requests the IRQ, registers the input device, and enables wakeup. IRQ only handles the press-side event and schedules timer polling to detect release/long-press persistence.
- Risks: Driver relies on repeated polling after press because hardware seems not to generate a direct release IRQ. Several regmap reads/writes ignore return values, which can mask hardware access failures. Shared IRQ usage plus write-to-clear event handling makes interrupt-source interactions important.
- Study notes: The important model is “IRQ detects BTN_OFF edge, timer confirms stable pressed/released state.” Suspend path only toggles a boolean used to synthesize a missed press right after resume.
