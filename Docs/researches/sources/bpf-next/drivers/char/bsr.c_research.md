# Research: sources/bpf-next/drivers/char/bsr.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/bsr.c`
- Purpose: IBM POWER Barrier Synchronization Register char driver exposing special cache-inhibited synchronization registers via `mmap`.
- Important symbols: `struct bsr_dev`; sysfs attributes `bsr_size`, `bsr_stride`, `bsr_length`; device creation path `bsr_add_node()` / `bsr_create_devs()`; file ops `bsr_open()` and `bsr_mmap()`.
- Dependencies: Open Firmware compatible nodes `"ibm,bsr"`, resource translation via `of_address_to_resource()`, char-device registration, and noncached IO remapping.
- Integration role: enumerates BSR regions from firmware, creates `/dev/bsr*` character devices plus sysfs metadata, and lets userspace map the register area for low-latency synchronization.
- Risks: hardware requires byte stores only, but the driver cannot enforce userspace access width beyond documentation; small-region mapping has special-case 4K remap behavior; cleanup is all-or-nothing if any node creation fails.
- Study notes: the driver is intentionally minimal because the ABI is “map and use hardware directly”; the interesting logic is in OF property interpretation (`ibm,lock-stride`, `ibm,#lock-bytes`) and device naming by register width.
