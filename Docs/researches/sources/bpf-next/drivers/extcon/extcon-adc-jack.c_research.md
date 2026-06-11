# Research: sources/bpf-next/drivers/extcon/extcon-adc-jack.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-adc-jack.c`
- Purpose: platform driver that maps ADC ranges to extcon cable states.
- Important symbols: `struct adc_jack_data`, `adc_jack_handler()` for ADC sampling and state updates, IRQ thread `adc_jack_irq_thread()`, and platform-data-driven `adc_jack_probe()`.
- Integration/deps: requires platform data (`struct adc_jack_pdata`), an IIO channel, one IRQ, and extcon managed allocation/registration. Wake support is optional via platform data.
- Risks/study notes: state handling is one-way for matched ranges: when a new range matches, it sets that cable true and returns without clearing previously asserted cable IDs, so stale states can persist across transitions. Probe is platform-data-centric; no DT/property parsing is visible here. IRQ acquisition collapses all negative returns into `-ENODEV`.
