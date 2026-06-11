# Research: sources/bpf-next/block/partitions/acorn.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/acorn.c`
- Purpose: implements several Acorn-family partition parsers: ADFS, Cumana, ICS, PowerTec, EESOX, and optional RISCiX/Linux subformats.
- Important symbols: `adfs_partition()`, `riscix_partition()`, `linux_partition()`, `adfspart_check_*()` functions, local on-disk structs (`riscix_record`, `linux_part`, `ics_part`, `ptec_part`, `eesox_part`).
- Configuration: large parts are conditionally compiled under `CONFIG_ACORN_PARTITION_*`; parser availability and sub-parser behavior change materially with config.
- Dependencies: ADFS boot-block helpers from `<linux/adfs_fs.h>`, generic parser helpers from `check.h`, sector reads via `read_part_sector()`.
- Integration role: supplies multiple probe callbacks used early in `check_part[]`, before MSDOS, because some formats may coexist with stale BIOS partition data.
- Risks/study notes: many formats are heuristic and legacy; sector numbers and cylinder math vary by vendor; several routines depend on boot-sector “magic” or checksum conventions rather than a strong global signature.
