# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_kms.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_kms.c`
- Low-level hardware/device initialization for QXL memory maps, ROM/RAM validation, ring creation, memslot setup, reset, and teardown.
- Important symbols: `qxl_device_init()/fini()`, `qxl_check_device()`, `setup_slot()/setup_hw_slot()`, `qxl_reinit_memslots()`, GC worker hookup.
- Dependencies: PCI BAR layout, io-mapping/ioremap, ROM/RAM ABI structs, TTM init, ring helpers, IRQ init, and host I/O reset/memslot commands.
- Integration role: bridges the PCI function into a working QXL transport before higher DRM/KMS layers start using it.
- Risks/study notes: ROM magic/version checks are the first hard ABI gate; teardown waits for outstanding releases after `qxl_io_notify_oom()`, so a wedged host can lengthen shutdown; the code prefers BAR4 for surfaces if present, else BAR1.
