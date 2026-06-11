# Research: sources/bpf-next/drivers/misc/cb710/core.c

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/cb710/core.c`
- Purpose: Core PCI driver for ENE CB710/720 multi-slot flash reader. Configures PCI registers, allocates per-slot platform devices, routes IRQs, and manages suspend/resume.
- Important symbols/config:
  - `cb710_pci_configure()` performs “magic writes” derived from Windows driver behavior.
  - `cb710_register_slot()` creates platform devices (`cb710-mmc`, `cb710-ms`, `cb710-sm`) backed by per-slot I/O offsets.
  - `cb710_irq_handler()` iterates slot handlers under `irq_lock`.
  - `cb710_probe()` detects active slot types from PCI config register `0x48`, maps BAR0, requests IRQ, allocates platform ID from `ida`, and registers slot devices.
- Dependencies/integration:
  - Depends on `linux/cb710.h` abstractions (`cb710_chip`, `cb710_slot`, slot masks, helper macros).
  - Presents each card slot as a child platform device for format-specific drivers.
- Risks:
  - Hardware enablement relies on undocumented config-register programming.
  - Slot registration/unregistration uses memory-ordering barriers and debug-only refcounts; correctness depends on subtle ordering around `irq_handler`.
  - Suspend simply frees IRQ; resume re-requests it, with minimal hardware reinit.
- Study notes: This is a classic bridge/core driver; the child-slot abstraction is the main architectural point.
