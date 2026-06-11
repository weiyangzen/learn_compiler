# Research: sources/bpf-next/drivers/vfio/mdev/mdev_driver.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/mdev/mdev_driver.c`
- Purpose: defines the `mdev` bus behavior and register/unregister helpers for mediated device drivers.
- Important symbols/config: `mdev_bus_type`, `mdev_register_driver()`, `mdev_unregister_driver()`, trivial `mdev_match()` that always returns 0.
- Dependencies/integration: drivers do not auto-match; they are bound explicitly by `device_driver_attach()` from the core.
- Risks: no autoprobe means parent/type code must explicitly trigger driver binding or devices remain inert.
- Study notes: this explains why the core can safely create mdev devices without broad bus matching side effects.
