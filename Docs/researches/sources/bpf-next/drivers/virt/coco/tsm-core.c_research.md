# Research: sources/bpf-next/drivers/virt/coco/tsm-core.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/tsm-core.c`
- Purpose: provides the `tsm` device class and registration API for TSM devices, with optional PCI/TSM integration.
- Important symbols: `struct tsm_dev`, `tsm_register()`, `tsm_unregister()`, `find_tsm_dev()`, `alloc_tsm_dev()`, `tsm_register_pci_or_reset()`, `tsm_class`, `tsm_ida`.
- Dependencies/integration: depends on `pci_tsm_register()/unregister()` and emits `KOBJ_CHANGE` when PCI/TSM ops become available.
- Risks: lifetime is device-model-driven; callers must treat returned `tsm_dev` as reference-managed. `find_tsm_dev()` uses `class_find_device()` but this file does not show a paired put helper; that is presumably external in headers.
- Study notes: this is infrastructure, not attestation logic; it standardizes discovery and userspace notification.
