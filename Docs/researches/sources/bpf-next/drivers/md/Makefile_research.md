# Research: sources/bpf-next/drivers/md/Makefile

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/md/Makefile`
- Build graph for MD RAID, device-mapper, and subdirectories such as `bcache/`, `persistent-data/`, `dm-vdo/`, and `dm-pcache/`.
- Important build wiring: object aggregates like `dm-mod-y`, `md-mod-y`, `raid456-y`, and `dm-cache-y` define composition; config-gated `obj-*` lines expose each RAID personality or DM target as builtin/module objects.
- Study notes: the comment about link order is substantive, not decorative: RAID personalities must initialize before `md.o` for autodetection/autoload paths; several features append extra objects only for builtin `y` configs (`md-autodetect.o`, `dm-init.o`, `dm-uevent.o`, `dm-zone.o`, `dm-ima.o`, `dm-audit.o`).
