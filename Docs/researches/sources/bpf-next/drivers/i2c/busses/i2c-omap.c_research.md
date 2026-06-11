# Research: sources/bpf-next/drivers/i2c/busses/i2c-omap.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-omap.c`
- Purpose: large TI OMAP I2C master driver spanning multiple IP revisions, FIFO/no-FIFO modes, IRQ and polling xfers, bus recovery, runtime PM, mux/pinctrl integration, and silicon errata handling.
- Key symbols/config: revision-specific register maps, `struct omap_i2c_dev`, clock/init logic in `omap_i2c_init()`, transfer core `omap_i2c_xfer_msg()/omap_i2c_xfer_common()`, threaded IRQ data mover `omap_i2c_xfer_data()`, and errata helpers `i207`/`i462`. OF matches select per-SoC flags; `clock-frequency` sets bus rate.
- Dependencies/integration/risk: integrates with platform bus, runtime PM, pinctrl, mux, generic bus recovery, and optional board-provided wakeup-latency hooks. Risk is concentrated in revision-dependent behavior, `bb_valid` bus-state heuristics after reset in multimaster scenarios, FIFO threshold programming, and errata-driven special sequencing for start/stop and TX underrun windows.
