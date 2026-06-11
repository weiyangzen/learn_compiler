# Research: sources/bpf-next/drivers/input/serio/Kconfig

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/serio/Kconfig`
- Purpose: configuration menu for the serio subsystem and concrete PS/2/serial input host drivers.
- Important symbols/configuration: top-level `CONFIG_SERIO`, library/helper options like `SERIO_LIBPS2`, raw/user-space access options (`SERIO_RAW`, `USERIO`), and platform/controller-specific drivers (`SERIO_I8042`, `SERIO_GPIO_PS2`, `SERIO_APBPS2`, etc.).
- Dependencies: many entries depend on architecture or bus symbols (`TTY`, `PCI`, `OF`, `HAS_IOMEM`, `ARCH_MIGHT_HAVE_PC_SERIO`, `HYPERV_VMBUS`).
- Integration role: this controls whether the serio core and the individual host drivers in `drivers/input/serio/` are built, which matters for F03’s pass-through serio port consumers.
- Risks: none in code flow, but build-time feature combinations determine whether PS/2 passthrough devices can actually bind to consumers.
- Study notes: for this subset, `SERIO` is the main bridge between RMI F03 passthrough and traditional PS/2 stack drivers like `psmouse`/`atkbd`.
