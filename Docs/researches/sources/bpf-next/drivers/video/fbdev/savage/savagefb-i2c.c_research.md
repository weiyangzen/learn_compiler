# Research: sources/bpf-next/drivers/video/fbdev/savage/savagefb-i2c.c

Source group: `group-003497-aafdcad2e3ec`
Grouped report: `Docs/researches/groups/group-003497-aafdcad2e3ec_research.md`

## `sources/bpf-next/drivers/video/fbdev/savage/savagefb-i2c.c`
- Purpose: DDC/EDID support for Savage chips via bit-banged I2C over either VGA CRT registers or MMIO GPIO-like registers.
- Important logic: chip-specific GPIO callbacks (`prosavage_*`, `savage4_*`) feed `i2c_algo_bit`; `savagefb_create_i2c_busses()` selects the right register block by chipset/revision; `savagefb_probe_i2c_connector()` prefers DDC EDID but falls back to firmware EDID.
- Dependencies/integration/risk: depends on `struct savagefb_par` from `savagefb.h`, fb EDID helpers, and Kconfig-gated build inclusion. Risks are register-selection fragility across chip revisions, use of `strcpy()` into adapter name, and DDC bus availability being implicit through `par->chan.par` rather than stronger capability flags.
