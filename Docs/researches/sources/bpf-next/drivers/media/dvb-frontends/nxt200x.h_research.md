# Research: sources/bpf-next/drivers/media/dvb-frontends/nxt200x.h

Source group: `group-002119-92436004e0fa`
Grouped report: `Docs/researches/groups/group-002119-92436004e0fa_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/nxt200x.h`
Public board-facing API for NXT200x. `struct nxt200x_config` carries only demod I2C address and a `set_ts_params()` callback used to switch punctured/non-punctured TS clocking depending on modulation. Integration is via `nxt200x_attach()` when the Kconfig option is reachable, else a warning stub. Study note: this minimal API means most board-specific behavior is delegated either to the tuner frontend or that single TS callback.
