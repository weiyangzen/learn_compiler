# Research: sources/bpf-next/drivers/media/pci/saa7146/Makefile

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7146/Makefile`
Builds the three SAA7146 board drivers into separate modules and adds `drivers/media/i2c` to the include path. Its integration role is simple but important: `obj-$(CONFIG_...)` ties Kconfig selections to `mxb.o`, `hexium_orion.o`, and `hexium_gemini.o`, while `ccflags-y` reflects direct inclusion of local-media I2C helper headers. Study note: this directory is extension-style only; the common SAA7146 core is expected from elsewhere.
