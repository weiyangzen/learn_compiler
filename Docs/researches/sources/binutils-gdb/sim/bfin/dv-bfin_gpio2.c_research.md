# Research: sources/binutils-gdb/sim/bfin/dv-bfin_gpio2.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_gpio2.c`
New-style BF54x GPIO model with `fer`, `data`, `dir_set/clear`, `inen`, and `mux`, but much less interrupt logic than the old GPIO block. It exposes bidirectional ports and forwards output changes when software toggles data/dir; input-side `bfin_gpio_port_event()` only accepts events when the pin is input-enabled and in peripheral mode (`fer` set). Risks are that no interrupt controller behavior is modeled, incoming events do not update stored `data`, and the semantics around `fer`/`inen` are easy to misread because the model treats this primarily as a peripheral-pin gateway.
