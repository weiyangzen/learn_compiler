# Research: sources/bpf-next/arch/mips/cavium-octeon/flash_setup.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/flash_setup.c`
- Purpose: platform driver that exposes bootbus flash as an MTD `map_info` device using bootbus region configuration read from hardware.
- Important symbols: serialized map accessors `octeon_flash_map_{read,write,copy_from,copy_to}`; probe `octeon_flash_probe`; DT match `compatible = "cfi-flash"`.
- Dependencies/config: relies on global `octeon_bootbus_sem`, bootbus CSR `CVMX_MIO_BOOT_REG_CFGX`, MTD map probing via `do_map_probe("cfi_probe", ...)`, and partition parsers `cmdlinepart` / optional `RedBoot`.
- Integration role: converts bootloader-configured flash chip-select geometry into a Linux physmap-like MTD device late in boot.
- Risks: assumes flash is arranged below `0x1fc00000`; only acts if region is enabled; no explicit unmap/remove path in this snippet; sizing is derived from aliasing convention rather than a DT size.
- Study notes: all flash accesses are semaphore-protected because bootbus is shared, and bank width is read directly from the hardware config register.
