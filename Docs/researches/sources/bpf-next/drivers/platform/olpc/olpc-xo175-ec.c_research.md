# Research: sources/bpf-next/drivers/platform/olpc/olpc-xo175-ec.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/olpc/olpc-xo175-ec.c`
- Purpose: XO-1.75-specific EC transport over SPI, plus event handling for power/battery/input and system poweroff.
- Key symbols: command whitelist table `olpc_xo175_ec_cmds`; SPI state machine driven by `olpc_xo175_ec_complete()` and channel enum `ec_chan_t`; transport callback `olpc_xo175_ec_cmd()` implementing command submission/response assembly with timeout.
- Dependencies: SPI target mode, GPIO `"cmd"`, input subsystem for `KEY_POWER`, power-supply notifications, generic OLPC EC core via `olpc_ec_driver_register()`.
- Integration role: registers the transport, starts background packet reads, creates the generic `"olpc-ec"` platform device, enables EC event mask, and optionally installs `pm_power_off`.
- Risks: protocol is interrupt/state-machine heavy and uses global singleton `olpc_ec`; poweroff loops forever sending `CMD_POWER_OFF`; unknown commands are permitted through if caller-provided response length fits, so whitelist is advisory for validation rather than hard enforcement.
- Study notes: suspend path sends `CMD_SUSPEND_HINT` then blocks further EC commands with `priv->suspended`; event channel maps directly into `power_supply_changed()`, wakeup, and synthetic power-button input events.
