# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-buttress.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-buttress.h`
- Purpose: exported buttress control/data structures and function prototypes.
- Important symbols: `struct ipu_buttress_ctrl`, `struct ipu_buttress_ipc`, `struct ipu_buttress`, power/auth/TSC/IRQ APIs.
- Integration role: interface between the core PCI device and auxiliary subsystem drivers.
- Risks: shared mutable state (`power_mutex`, `auth_mutex`, `ipc_mutex`, cached WDT/ref clock) means consumers must respect the helper API instead of poking registers directly.
- Study notes: `ipu_buttress_ctrl` encodes per-subsystem power-control policy; follow where instances are defined elsewhere.
