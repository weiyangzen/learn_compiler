# Research: sources/bpf-next/arch/sh/boards/mach-r2d/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-r2d/setup.c`
Purpose: main platform inventory for RTS7751R2D, including CF IDE, SPI RTC, heartbeat, SM501, flash, trapped I/O, and power-off. Important symbols: `r2d_chip_select()` drives the Epson RTC CS line, `cf_trapped_io` converts unsupported 8-bit ATA accesses, `rts7751r2d_devices_setup()` conditionally registers flash only on R2D-PLUS, and `rts7751r2d_setup()` also tweaks SM501 DRAM control bits directly. Dependencies/integration: SPI bitbang-style SH SCI driver, SM501 framebuffer/USB/UART initdata, trapped I/O framework, and machine-vector power-off/IRQ hooks. Risks/study: direct SM501 DRAM programming is board-critical; the trapped-I/O ATA workaround is again essential for correctness.
