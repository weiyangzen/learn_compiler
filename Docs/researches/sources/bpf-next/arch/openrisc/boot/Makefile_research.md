# Research: sources/bpf-next/arch/openrisc/boot/Makefile

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/boot/Makefile`
Purpose: boot-image rule for `vmlinux.bin`. It defines `OBJCOPYFLAGS_vmlinux.bin := -O binary` and an `if_changed,objcopy` rule, integrating boot artifact generation with Kbuild.
