# Research: sources/bpf-next/drivers/char/hw_random/amd-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/amd-rng.c`
- Purpose: Legacy PCI-discovered AMD 76x/768-style RNG driver using PM I/O space.
- Important symbols: `amd_rng_read()` polls `RNGDONE` then reads `RNGDATA`; `amd_rng_init()` enables RNG and PMIO via PCI config bytes `0x40/0x41`; manual module-global `struct hwrng amd_rng`.
- Dependencies: PCI config space discovery by ID table, `request_region` + `ioport_map`, hwrng core.
- Integration role: Scans PCI devices at module init without registering a PCI driver, then registers exactly one hwrng provider if found.
- Risks: Global singleton object prevents multiple devices; read loop timeout is derived from requested bytes and may return partial data; manual lifetime management is older and less robust than devm patterns.
- Study notes: This driver uses `.read`, not `.data_present/.data_read`, so core buffering paths call it directly.
