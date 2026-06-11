# Research: sources/bpf-next/drivers/staging/fbtft/internal.h

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/fbtft/internal.h`
- Purpose: small internal header for non-public helpers shared inside the FBTFT core.
- Important symbols: `fbtft_sysfs_init()`, `fbtft_sysfs_exit()`, `fbtft_expand_debug_value()`, `fbtft_gamma_parse_str()`.
- Dependencies/integration: included by `fbtft-core.c` and `fbtft-sysfs.c`; keeps sysfs/gamma helpers out of the public header.
- Risks: none in the file itself; it is purely an internal declaration surface.
- Study notes: useful for separating exported driver API in `fbtft.h` from core-private plumbing.
