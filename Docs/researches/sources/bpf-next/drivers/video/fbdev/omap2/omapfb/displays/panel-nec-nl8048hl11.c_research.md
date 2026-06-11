# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-nec-nl8048hl11.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-nec-nl8048hl11.c`
Purpose: SPI-configured DPI panel driver for NEC NL8048HL11, including a long initialization register table and PM suspend/resume hooks.

Important symbols/configuration: `nec_8048_init_seq[]` is the panel register script; `nec_8048_spi_send()` packs register/data into a 32-bit SPI word; `init_nec_8048_wvga_lcd()` replays the sequence; `nec_8048_panel_timings` define the WVGA mode; PM hooks send sleep/reinit commands on suspend/resume.

Dependencies/integration role: OF-only SPI driver, upstream DSS DPI source via graph lookup, reset GPIO, and DSS display registration.

Risks: init happens in probe before allocation/registration success, so partial-failure cleanup leaves panel touched; comments note existing DT reset polarity is incorrect and code compensates; SPI writes log but mostly ignore individual errors.

Study notes: this is another “DPI data path + SPI control path” panel, but with explicit PM behavior absent from some peers.
