# Research: sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_devlink.c

Source group: `group-002361-a2a0c5171c9c`
Grouped report: `Docs/researches/groups/group-002361-a2a0c5171c9c_research.md`

## `sources/bpf-next/drivers/net/can/usb/etas_es58x/es58x_devlink.c`
- Purpose: Parses vendor product-info strings and exposes firmware/bootloader/hardware revision plus serial number through devlink info.
- Important symbols/config: descriptor index `ES58X_PROD_INFO_IDX`, parsers `es58x_parse_sw_version()` / `es58x_parse_hw_rev()`, validation helpers, and `es58x_devlink_info_get()`.
- Dependencies: USB string retrieval via `usb_cache_string()`, C string parsing helpers, and devlink info reporting APIs.
- Integration role: called from `es58x_probe()` through `es58x_parse_product_info()`, then queried later via devlink. Parsing failure is intentionally non-fatal and leaves sentinel invalid values.
- Risks: parsing depends on vendor string formats and uses heuristic prefix search (`"FW"`, `"BL"`, first `'H'`), so firmware format changes can silently degrade metadata quality without affecting device function.
- Study notes: operationally optional, but useful for understanding how the ETAS driver surfaces hardware identity without custom sysfs files.
