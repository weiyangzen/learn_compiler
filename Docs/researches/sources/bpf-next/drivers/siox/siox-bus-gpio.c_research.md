# Research: sources/bpf-next/drivers/siox/siox-bus-gpio.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/siox/siox-bus-gpio.c`
- Purpose: GPIO-based SIOX master implementation that bit-bangs the four signal lines and registers a `siox_master`.
- Key symbols/config: `struct siox_gpio_ddata`; timing knobs `siox_clkhigh_ns`, `siox_loadhigh_ns`, `siox_bytegap_ns`; core transfer routine `siox_gpio_pushpull()`; DT match `"eckelmann,siox-gpio"`.
- Dependencies/integration: consumes the core master API from [`siox.h`](sources/bpf-next/drivers/siox/siox.h), GPIO descriptor API, platform driver model, and devm-managed master registration.
- Risks: `siox_loadhigh_ns` and `siox_bytegap_ns` default to zero here; the driver hard-codes `busno = 0`; timing is pure busy-wait `ndelay()`, so CPU cost and timing quality depend on platform.
- Study notes: protocol detail to remember: `dout` is logically inverted, and set/get buffers are aligned from the end of the transfer window.
