# Research: sources/bpf-next/include/linux/pstore_blk.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pstore_blk.h`
Purpose: block-device-backed pstore backend registration/config API. It defines `struct pstore_device_info`, registration functions, `struct pstore_blk_config`, and `pstore_blk_get_config()`. Integration layers on `pstore.h` and `pstore_zone.h`; study note is that configuration is explicit about per-frontend sizing and dump-reason limits.
