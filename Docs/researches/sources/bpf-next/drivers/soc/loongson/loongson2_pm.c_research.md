# Research: sources/bpf-next/drivers/soc/loongson/loongson2_pm.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/loongson/loongson2_pm.c`
- Purpose: Loongson-2 PM controller driver providing power-button input, wake-status management, IRQ-based wake handling, and suspend-to-RAM plumbing.
- Important symbols/config: singleton `loongson2_pm`; PM register offsets/bit definitions; suspend ops `loongson2_suspend_ops`; `loongson2_power_button_init()` and IRQ handler `loongson2_pm_irq_handler()`.
- Dependencies/integration: DT match `loongson,ls2k0500-pmc`, MMIO + IRQ resource, LoongArch suspend helpers, optional `loongson,suspend-address` property, input subsystem, and child population for reboot/poweroff helpers.
- Risks/study notes: global singleton state means only one controller is expected. Power button IRQs are ignored while `suspended` is true except for wake bookkeeping. `input_allocate_device()` error check uses `if (!dev)` instead of checking `button`, which looks like a bug and could miss allocation failure.
