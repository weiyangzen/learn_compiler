# Research: sources/bpf-next/arch/mips/loongson64/pm.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/pm.c`
Purpose: suspend-to-firmware support for LEFI systems. `lefi_pm_enter()` calls the assembly helper `loongson_lefi_sleep()` with firmware suspend address, and `loongson_pm_init()` installs the suspend ops only for `LOONGSON_LEFI`. Integration role is intentionally small and firmware-mediated.
