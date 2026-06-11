# Research: sources/bpf-next/drivers/i2c/busses/i2c-octeon-platdrv.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-octeon-platdrv.c`
- Purpose: platform-driver wrapper that instantiates the Octeon shared core, wires interrupts, chooses CN78xx-style dual-IRQ handling, sets frequency, and registers the adapter.
- Key symbols/config: interrupt enable/disable variants (`octeon_i2c_int_enable78`, `octeon_i2c_hlc_int_enable78`), probe-time register offsets, DT `clock-frequency`/legacy `clock-rate`, and adapter setup with recovery info.
- Dependencies/integration/risk: depends on the shared core APIs and Octeon platform clock helper `octeon_get_io_clock_rate()`. Risk areas are IRQ reference counting with atomics, CN78xx split IRQ topology, and legacy-model detection (`OCTEON_IS_MODEL(OCTEON_CN38XX)`) used to trigger broken-IRQ detection.
