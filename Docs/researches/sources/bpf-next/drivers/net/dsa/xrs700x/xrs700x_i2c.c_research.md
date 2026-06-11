# Research: sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x_i2c.c

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/xrs700x/xrs700x_i2c.c`
- Purpose: I2C transport for XRS700x built on custom regmap callbacks.
- Important symbols: packed on-wire `struct xrs700x_i2c_cmd` with big-endian 32-bit register and 16-bit value; `xrs700x_i2c_reg_read/write()` implement device-specific I2C framing; `xrs700x_i2c_regmap_config` defines a no-cache 32-bit-reg/16-bit-val regmap; probe/remove/shutdown bind to the shared XRS700x core.
- Dependencies/integration: uses regmap custom bus operations plus `xrs700x_switch_alloc/register/remove/shutdown`; OF match data supplies the expected chip ID/name/port-count tuple.
- Risks: the transport trusts device framing completely and only checks negative I2C return codes. Range validation is not done here; it relies on the core’s register constants and chip behavior.
- Study notes: this file is the concrete example of how XRS700x frontends are expected to look: allocate shared state, initialize `regmap`, then hand off to the common DSA core.
