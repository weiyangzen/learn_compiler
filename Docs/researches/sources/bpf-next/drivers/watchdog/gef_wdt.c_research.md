# Research: sources/bpf-next/drivers/watchdog/gef_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/gef_wdt.c`
- Purpose: GE FPGA watchdog userspace driver exposing `/dev/watchdog` and programming a big-endian watchdog configuration register.
- Key symbols/config: global MMIO pointer `gef_wdt_regs`, `gef_wdt_toggle_wdc()` toggles either enable or service 2-bit fields, timeout expressed as `gef_wdt_count = (timeout * bus_clk) >> 8`, module param `nowayout`.
- Dependencies/integration: OF platform device with compatible `gef,fpga-wdt`; uses `fsl_get_sys_freq()` for bus clock estimate; misc device and classic ioctl interface instead of watchdog core.
- Risks/study notes: only one watchdog instance supported due to global state; bus clock default is `133` “in MHz” but stored as plain integer and used directly in timeout math, so unit interpretation is hardware-specific; `wdt_status` mostly reports keepalive activity, not hardware fault state.
