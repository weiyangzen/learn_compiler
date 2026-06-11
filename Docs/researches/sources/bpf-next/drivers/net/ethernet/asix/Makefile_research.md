# Research: sources/bpf-next/drivers/net/ethernet/asix/Makefile

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/asix/Makefile`
- Purpose: build rules for the ASIX driver subset shown here.
- Important symbols: `obj-$(CONFIG_SPI_AX88796C) += ax88796c.o` and `ax88796c-y := ax88796c_main.o ax88796c_ioctl.o ax88796c_spi.o`.
- Integration role: links the core netdev logic, ethtool/ioctl layer, and SPI transport helpers into one module/object.
- Study notes: the split is architectural, with `main` owning lifecycle/data path, `ioctl` owning ethtool/MDIO surface, and `spi` owning wire transport.
