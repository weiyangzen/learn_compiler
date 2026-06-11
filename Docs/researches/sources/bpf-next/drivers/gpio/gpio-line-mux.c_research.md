# Research: sources/bpf-next/drivers/gpio/gpio-line-mux.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-line-mux.c`
- Purpose: virtual input-only gpiochip that reads multiple logical lines by selecting a mux state then sampling one physical GPIO.
- Important symbols/configuration: `gpio-line-mux-states` property defines logical-to-mux-state mapping; `gpio_lmux_gpio_get()` selects a state with `mux_control_select_delay()`, reads `muxed_gpio`, then deselects; `MUX_SELECT_DELAY_US` is fixed at 100 µs.
- Dependencies/integration: OF platform driver (`gpio-line-mux`); depends on mux consumer API and one GPIO descriptor named `"muxed"`.
- Risks/study notes: no caching or locking around mux use, so serialization relies on mux framework semantics and gpiochip call patterns; all lines are input-only; property count of zero is rejected.
