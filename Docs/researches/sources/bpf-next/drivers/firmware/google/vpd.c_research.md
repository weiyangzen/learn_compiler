# Research: sources/bpf-next/drivers/firmware/google/vpd.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/vpd.c`
Purpose: expose Google VPD sections and decoded key/value entries via sysfs. Important symbols are `struct vpd_cbmem`, `struct vpd_section`, `struct vpd_attrib_info`, `vpd_section_init()`, `vpd_sections_init()`, and the callback-driven attribute creation path using `vpd_decode_string()`. Dependencies: coreboot bus, firmware kobject, `memremap()`, sysfs bin files, and `vpd_decode.[ch]`. Integration role: turns one `CB_TAG_VPD` blob into `firmware/vpd`, raw `ro_raw`/`rw_raw` blobs, and per-key files under `ro/` and `rw/`. Risks/study notes: invalid key names are silently skipped to keep sysfs-safe naming; parse failures during attribute generation do not seem to abort section creation.
