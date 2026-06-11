# Research: sources/bpf-next/drivers/staging/fbtft/fbtft-sysfs.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fbtft-sysfs.c`
- Purpose: sysfs support for runtime debug level and gamma tables, plus gamma-string parsing.
- Important symbols: `fbtft_gamma_parse_str()`, `fbtft_expand_debug_value()`, `fbtft_sysfs_init()`, `fbtft_sysfs_exit()`, `debug` and `gamma` device attributes.
- Dependencies/integration: used from `fbtft-core.c` during framebuffer registration; relies on `par->gamma` metadata and optional `par->fbtftops.set_gamma`.
- Risks: parser is strict about curve/value counts and token formatting; extra separators or missing values return `-EINVAL`. Gamma updates only become persistent after both parsing and `set_gamma()` succeed.
- Study notes: shorthand debug levels `1..7` are expanded into bitmasks, so user-visible debug values may not match raw input.
