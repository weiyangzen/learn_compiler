# Research: sources/bpf-next/drivers/i2c/muxes/i2c-arb-gpio-challenge.c

Source group: `group-001917-917248caca0d`
Grouped report: `Docs/researches/groups/group-001917-917248caca0d_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-arb-gpio-challenge.c`
- Purpose: GPIO-based two-master arbitration driver implemented as a single-channel I2C arbitrator/mux.
- Important symbols: `struct i2c_arbitrator_data`; select/deselect callbacks `i2c_arbitrator_select()` and `i2c_arbitrator_deselect()`; platform probe that allocates an `i2c_mux_core` with `I2C_MUX_ARBITRATOR`.
- Configuration/data flow: DT supplies `our-claim`, `their-claim`, optional timing properties `slew-delay-us`, `wait-retry-us`, `wait-free-us`, and `i2c-parent`.
- Dependencies: GPIO descriptors, OF parsing, generic mux core, and the parent adapter fetched from DT.
- Integration role: exposes the arbitrated shared bus as one child adapter whose every transfer first claims the bus through the GPIO protocol.
- Risks: protocol assumes exactly one competing master and polling-based synchronization; timing properties directly affect fairness and timeout behavior.
- Study notes: this is a clean example of using the mux framework for arbitration rather than channel selection.
