# Research: sources/bpf-next/drivers/watchdog/wdt_pci.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/wdt_pci.c`
- Purpose: PCI variant of the ICS WDT500/501 driver, structurally parallel to `wdt.c` but with PCI setup and slightly different programming sequence.
- Important symbols/config: global single-device policy via `dev_count`, module params matching ISA driver, PCI probe/remove, start/stop/ping helpers with `udelay(8)` spacing, shared IRQ handler `wdtpci_interrupt()`.
- Dependencies/integration: PCI resource BAR 2, `wd501p.h` in PCI mode, reboot notifier, miscdevices for watchdog and temperature.
- Risks: only one card supported globally because of `/dev/watchdog`; like the ISA driver, it bypasses the generic watchdog core; direct global state (`io`, `irq`, `expect_close`) makes multi-device extension nontrivial.
- Study notes: compare with `wdt.c` to see what changed for PCI hardware, especially the clock source and `CTR2` programming differences.
