# Research: sources/bpf-next/drivers/input/misc/ibm-panel.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/ibm-panel.c`
- Purpose/flow: I2C slave driver for an IBM operation panel; it buffers an 11-byte command stream from host writes, validates framing/checksum, and translates the third byte into one of three button events.
- Key symbols/config/deps/study: `ibm_panel_i2c_slave_cb()` assembles packets under a spinlock, `ibm_panel_calculate_checksum()` implements the additive checksum, and `linux,keycodes` configures the three reported buttons with defaults `BTN_NORTH/BTN_SOUTH/BTN_SELECT`; it depends on the I2C slave API and input core. Risk/study note: only fixed-size commands are accepted, read requests always return `0xff`, and header validation uses `&&`, meaning rejection happens only if both header bytes are wrong.
