# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/Makefile

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/Makefile`
- **Purpose:** Per-feature object list for the `b43` module.
- **Important symbols/config:** Always-built core pieces include `main.o`, `bus.o`, `phy_common.o`, `sysfs.o`, `xmit.o`, `dma.o`, `pio.o`, `rfkill.o`, and `ppr.o`. PHY-specific objects are gated by `CONFIG_B43_PHY_*`; LEDs, SDIO, and debugfs are optional.
- **Integration role:** Produces `b43.o` from many feature slices, reflecting the Kconfig matrix.
- **Dependencies:** Directly mirrors `b43/Kconfig` options.
- **Risks:** Object composition changes significantly by config, so call graphs differ between kernels.
- **Study notes:** A quick map of subsystem boundaries: transport (`dma.o`, `pio.o`), bus (`bus.o`), RF/PHY (`phy_*`, `radio_*`, `lo.o`), and observability (`debugfs.o`, `sysfs.o`, `leds.o`).
