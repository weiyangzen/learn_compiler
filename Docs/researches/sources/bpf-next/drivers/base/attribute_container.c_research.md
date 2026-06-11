# Research: sources/bpf-next/drivers/base/attribute_container.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/base/attribute_container.c`
Purpose: legacy driver-core utility for attaching class devices/attributes to matching devices without embedding storage in every device. Important symbols are `struct internal_container`, registration APIs, `attribute_container_add_device/remove_device()`, trigger helpers, and add/remove attribute helpers.

Dependencies/integration: relies on `struct attribute_container` callbacks from public headers and driver-core device/class infrastructure from `base.h`. Risks/study notes: matching and iteration are global under a mutex, and several comments flag awkward iterator-break behavior; callers need to understand the two-phase add/remove patterns.
