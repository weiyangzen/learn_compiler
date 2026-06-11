# Research: sources/bpf-next/drivers/char/agp/backend.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/agp/backend.c`
- Purpose: common AGPGART backend: bridge registration, initialization/cleanup, scratch page and GATT setup, key-list allocation, module ownership, and global bridge tracking.
- Important symbols: exported globals `agp_bridge`, `agp_bridges`, `agp_find_bridge`; public APIs `agp_backend_acquire()`, `agp_backend_release()`, `agp_alloc_bridge()`, `agp_put_bridge()`, `agp_add_bridge()`, `agp_remove_bridge()`; initialization helpers `agp_backend_initialize()` / `agp_backend_cleanup()`.
- Dependencies: core kernel memory/device APIs, AGP backend/chipset contracts from `agp.h`.
- Integration role: every chipset driver allocates a bridge, fills driver/dev fields, and hands it here; this file does the generic initialization sequence and maintains the global list.
- Risks: singleton/global assumptions remain (`agp_bridge` set to first bridge); error paths juggle scratch page, GATT, and key-list ownership manually; `agp_put_bridge()` nulls `agp_bridge` only when bridge list is empty.
- Study notes: this is the central AGP lifecycle file; read it before any chipset driver to understand what callbacks must provide.
