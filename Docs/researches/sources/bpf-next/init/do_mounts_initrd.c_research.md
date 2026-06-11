# Research: sources/bpf-next/init/do_mounts_initrd.c

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/init/do_mounts_initrd.c`
- Purpose: legacy initrd loading path and early `initrd`/`initrdmem` parameter parsing.
- Important symbols: globals `initrd_start/end`, `phys_initrd_start/size`, `mount_initrd`, boot params `noinitrd`, `initrdmem`, `initrd`, and function `initrd_load()`.
- Dependencies/integration: uses `rd_load_image()` from `do_mounts_rd.c`, creates `/dev/ram`, consumes `/initrd.image`, and emits deprecation warnings.
- Risks: both `noinitrd` and initrd-based boot are explicitly deprecated here; warning text says removal is planned. `early_initrd()` simply aliases `early_initrdmem()`, so both parameters share parsing behavior.
- Study notes: this is compatibility code; modern path is initramfs, not this RAM-disk loader.
