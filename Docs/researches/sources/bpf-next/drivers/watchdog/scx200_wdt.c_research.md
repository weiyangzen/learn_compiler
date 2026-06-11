# Research: sources/bpf-next/drivers/watchdog/scx200_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/scx200_wdt.c`
Legacy miscdevice-style watchdog driver for National Semiconductor SCx200, exposing `/dev/watchdog` directly instead of using the newer watchdog core registration helpers. Key state is `margin`, `nowayout`, `wdto_restart`, `expect_close`, `open_lock`, and the register helpers around `scx200_cb_base`/`SCx200_WDT_*`; timeout is converted by `W_SCALE` and programmed via raw port I/O under `scx_lock`. It depends on `linux/scx200.h`, reboot notifiers, and I/O port reservation; risks are global mutable state, no upper bound check on `margin`, and older magic-close/open-singleton behavior that differs from modern watchdog subsystem patterns.
