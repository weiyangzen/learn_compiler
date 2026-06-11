# Research: sources/bpf-next/arch/mips/lantiq/falcon/reset.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/falcon/reset.c`
Purpose: Falcon restart/halt/poweroff hooks.

Important symbols/configuration: `machine_restart()` writes boot password registers plus watchdog registers to trigger reboot; `ltq_boot_select()` is a dummy always returning `BS_SPI`; hooks are installed by `arch_initcall(mips_reboot_setup)`.

Dependencies/integration: integrates with MIPS reboot globals (`_machine_restart`, `_machine_halt`) and Lantiq MMIO helpers.

Risks: halt/poweroff are effectively infinite stop paths via `unreachable()` after IRQ disable; reboot logic is hardware-magic-heavy and not abstracted.

Study notes: this is bare-metal board control, not a generic restart framework.
