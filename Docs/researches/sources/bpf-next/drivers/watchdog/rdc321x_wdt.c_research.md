# Research: sources/bpf-next/drivers/watchdog/rdc321x_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rdc321x_wdt.c`
- Purpose/integration: miscdevice watchdog for RDC321x, using a software timer to periodically re-arm a very short hardware watchdog via PCI config-space writes on the southbridge device supplied in platform data.
- Key symbols/config: global `ticks` budget counts down in `rdc321x_wdt_trigger()`; `struct rdc321x_wdt_pdata` provides `sb_pdev`; resource `"wdt-reg"` gives config register offset; `RDC_WDT_INTERVAL` is `HZ/10+1`.
- Risks/study notes: `stop()` intentionally returns `-EIO`, so disable requests report failure even though state is changed; timeout/user semantics are nonstandard because userspace only resets `ticks` while kernel timer does actual hardware pinging; heavy reliance on platform data and PCI config side effects.
