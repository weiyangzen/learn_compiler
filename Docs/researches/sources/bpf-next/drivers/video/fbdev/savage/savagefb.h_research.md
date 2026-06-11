# Research: sources/bpf-next/drivers/video/fbdev/savage/savagefb.h

Source group: `group-003497-aafdcad2e3ec`
Grouped report: `Docs/researches/groups/group-003497-aafdcad2e3ec_research.md`

## `sources/bpf-next/drivers/video/fbdev/savage/savagefb.h`
- Purpose: shared private header for Savage fbdev submodules; defines chip IDs/families, register constants, state structs, BCI acceleration command macros, VGA/MMIO accessors, and exported helper prototypes.
- Important symbols: `struct savagefb_par` is the central runtime object holding PCI/MMIO/video mappings, saved register state, I2C channel, pseudo-palette, acceleration function pointers, panel information, and palette cache. Helper macros like `VGArCR`, `VGAwSEQ`, `BCI_SEND`, and chip-family predicates are used pervasively by all three `.c` files.
- Dependencies/integration/risk: pulls in fb/i2c/vga headers plus local `../edid.h`; it is effectively the internal ABI for the Savage driver split. Study note: understanding `video` vs `mmio` mappings, `bci_base`/`cob_*`, and `display_type` is necessary before reading the driver core.
