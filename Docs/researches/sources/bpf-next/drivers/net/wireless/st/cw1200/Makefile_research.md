# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/Makefile

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/Makefile`
- Splits the driver into a common object archive (`cw1200_core-y`) and separate transport objects (`cw1200_wlan_sdio-y`, `cw1200_wlan_spi-y`).
- `CONFIG_PM` adds `pm.o` into the common core.
- Integration role: shows the internal subsystem breakdown: firmware I/O, tx/rx, main, queue, hwio, BH, WSM, STA, scan, debug, plus optional PM.
- Study note: object grouping makes the core reusable across SDIO and SPI frontends.
