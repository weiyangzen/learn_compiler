# Research: sources/bpf-next/drivers/mfd/si476x-cmd.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/si476x-cmd.c`
- Purpose: Command protocol implementation for Si476x AM/FM/WB radio chips.
- Important symbols/config:
  - Defines command IDs, per-revision argument/response sizes, bit masks, and a revision-dispatch vtable `si476x_cmds_vtable`.
  - `si476x_core_send_command()` is the central primitive: send bytes, wait for CTS, read response, parse generic error status.
  - Command wrappers cover property access, power up/down, tune/seek, RSQ, RDS, ACF, AGC, pin mux, and phase diversity.
- Dependencies/integration:
  - Relies on `struct si476x_core` fields such as waitqueues (`command`, `tuning`), atomics (`cts`, `stc`), revision, pinmux, and I2C transfer helper `si476x_core_i2c_xfer()`.
  - Exported symbols are the control surface used by the core and likely radio/codec children.
- Risks:
  - Revision-specific protocol handling is intricate; response sizes and field layouts vary.
  - Uses `BUG_ON()` if `core->revision` is invalid before dispatch.
  - `si476x_core_send_command()` treats missing CTS as warning first and may still attempt to read a response.
- Study notes: Start with `si476x_core_send_command()`, then the vtable, then the handful of command families actually used by probe/startup (`POWER_UP`, `FUNC_INFO`, pin config).
