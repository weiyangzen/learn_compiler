# Research: sources/bpf-next/drivers/mtd/maps/sun_uflash.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/sun_uflash.c`
- Purpose: Open Firmware/platform driver for Sun user-programmable flash devices, explicitly excluding non-user OBP flash.
- Key symbols/config: requires OF node name `"flashprom"` and property `"user"`; `uflash_devinit()` copies `uflash_map_templ`, sizes from `resource[0]`, optionally uses OF `"model"` as the MTD name, and probes with `"cfi_probe"`.
- Dependencies/integration/risk: depends on OF resource layout, `of_ioremap()`, and the platform bus. Risks: direct indexing into `op->resource[0/1]` assumes resource shape, `resource[1].flags` is treated as a non-CFI discriminator, and `mtd_device_register()` errors are ignored.
