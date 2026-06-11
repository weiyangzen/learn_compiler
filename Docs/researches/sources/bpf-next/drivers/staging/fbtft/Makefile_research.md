# Research: sources/bpf-next/drivers/staging/fbtft/Makefile

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/Makefile`
Builds the `fbtft` core (`fbtft-core.o`, `fbtft-sysfs.o`, `fbtft-bus.o`, `fbtft-io.o`) plus controller-specific modules keyed by `CONFIG_FB_TFT_*`. Integration role is straightforward kbuild assembly. Visible risk: `fb_ssd1325.o` is tied to `CONFIG_FB_TFT_SSD1305` instead of a dedicated `SSD1325` symbol, which looks like a build-selection mistake.
