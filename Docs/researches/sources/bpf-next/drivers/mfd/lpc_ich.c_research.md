# Research: sources/bpf-next/drivers/mfd/lpc_ich.c

Source group: `group-002291-51cc664c6011`
Grouped report: `Docs/researches/groups/group-002291-51cc664c6011_research.md`

## `sources/bpf-next/drivers/mfd/lpc_ich.c`
Purpose: Intel LPC/ICH bridge MFD driver that exposes watchdog, GPIO/pinctrl, and SPI flash controller subdevices across many Intel chipsets.

Important symbols/configuration:
- Large chipset taxonomy in `enum lpc_chipsets`, `lpc_chipset_info[]`, and `lpc_ich_ids[]`; these tables drive almost all runtime behavior.
- Resource templates: `wdt_ich_res`, `gpio_ich_res`, `intel_spi_res`, plus Apollo Lake/Denverton GPIO resource layouts.
- `struct lpc_ich_priv` caches PCI config register offsets and saved enable bits for restore.
- Key init paths: `lpc_ich_init_wdt`, `lpc_ich_init_gpio`, `lpc_ich_init_pinctrl`, `lpc_ich_init_spi`.
- Config-space enable helpers temporarily turn on ACPI/GPIO/PMC decode and restore them on remove or failure.

Dependencies/integration:
- Depends on PCI, ACPI, MFD, P2SB helpers, pinctrl presence checks, Intel SPI boardinfo, watchdog platform data.
- Child names include `iTCO_wdt`, `gpio_ich`, `intel-spi`, `apollolake-pinctrl`, `denverton-pinctrl`.
- Some children receive platform data or software nodes assembled here.

Risks:
- Uses global mutable `struct mfd_cell` and `struct resource` templates; probe-time mutation is simple but can be awkward if multiple instances exist concurrently.
- Resource-conflict handling is deliberately permissive; it may partially instantiate functionality and warn rather than fail.
- Writes PCI config bits to enable decode windows, so cleanup/restoration correctness matters.
- SPI write-enable callbacks depend on chipset-specific register semantics and hidden P2SB behavior.

Study notes:
- This file is mostly data-driven chipset plumbing.
- The main architectural pattern is “discover chipset variant from PCI ID, synthesize resources, then surface legacy southbridge blocks as platform children”.
