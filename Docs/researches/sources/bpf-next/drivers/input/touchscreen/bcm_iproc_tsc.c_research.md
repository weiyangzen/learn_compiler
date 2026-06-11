# Research: sources/bpf-next/drivers/input/touchscreen/bcm_iproc_tsc.c

Source group: `group-002032-261fe5c0923c`
Grouped report: `Docs/researches/groups/group-002032-261fe5c0923c_research.md`

## `sources/bpf-next/drivers/input/touchscreen/bcm_iproc_tsc.c`
- Purpose: platform driver for Broadcom iProc on-chip touchscreen controller using memory-mapped registers exposed through a syscon regmap.
- Important symbols/config:
  - Register offsets and bitfields define FIFO/pen interrupts, control timing fields, and analog/power enable bits.
  - `struct tsc_param` captures both timing knobs (`scanning_period`, `debounce_timeout`, etc.) and touchscreen coordinate properties.
  - `iproc_default_config` mirrors hardware reset defaults except FIFO threshold.
- Dependencies/integration:
  - Uses platform bus, syscon/regmap, clocks, OF property parsing, and Linux input.
  - Probe looks up the shared syscon phandle `ts_syscon`, gets `tsc_clk`, parses DT properties, requests a shared IRQ, and registers a simple single-touch input device.
- Runtime behavior:
  - `iproc_ts_start()` enables the clock, programs thresholds/timing/power bits, and unmasks FIFO/pen interrupts.
  - IRQ handler clears W1C interrupt status, reports pen up/down, drains `fifo_threshold` coordinate entries, converts packed 16-bit words to 12-bit X/Y, and applies optional inversion.
- Risks:
  - The driver assumes the FIFO interrupt should yield exactly `fifo_threshold` valid samples; it does not inspect FIFO level, so stale/invalid reads rely on the `INVALID_COORD` sentinel.
  - No suspend/resume ops are present; lifecycle is open/close only.
  - DT property names here are generic/custom (`scanning_period`, `debounce_timeout`, etc.), not common touchscreen bindings.
- Study notes: unlike most files here, this is a platform/syscon driver rather than an external SPI/I2C controller.
