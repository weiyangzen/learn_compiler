# Research: sources/bpf-next/drivers/mfd/si476x-i2c.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/si476x-i2c.c`
- Purpose: Core I2C MFD driver for Si4761/4764/4768 radio chips, handling power sequencing, IRQ/polling, revision detection, RDS draining, and child registration.
- Important symbols/config:
  - `si476x_core_start()/stop()/set_power_state()` manage regulators, reset GPIO, IRQ/polling activation, power-up/down commands, and pinmux programming.
  - `si476x_core_get_and_signal_status()` decodes status bits into CTS/STC wakeups and RDS FIFO draining.
  - Probe allocates `struct si476x_core`, builds regmap, requests supplies/reset GPIO/IRQ, determines firmware revision via temporary power-up and `FUNC_INFO`, then registers `si476x-radio` and optionally `si476x-codec`.
- Dependencies/integration:
  - Depends on platform data for power-up parameters, pinmux, reset GPIO, and diversity mode; probe fails without platform data.
  - Uses `si476x-cmd.c` exported command helpers extensively.
  - RDS data is buffered in a kfifo and exposed to consumers via child drivers.
- Risks:
  - `si476x_core_i2c_xfer()` uses a function-static `io_errors_count`, so error accounting is shared across all device instances.
  - Driver mixes hard-reset and soft power-down paths; inconsistent failures can leave `power_state` as `SI476X_POWER_INCONSISTENT`.
  - Polling mode and IRQ mode have different status/CTS timing behavior, including a special POWER_UP workaround.
- Study notes: The probe/start/IRQ/RDS flow is the key architecture. The optional codec child is gated by both chip type and pinmux configuration.
