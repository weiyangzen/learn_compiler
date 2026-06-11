# Research: sources/bpf-next/arch/xtensa/boot/boot-elf/bootstrap.S

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/boot/boot-elf/bootstrap.S`
Purpose: minimal reset/bootstrap for ELF boot: optional bootparam blob, MMU setup, PS/window init, and jump into kernel entry.
Key pieces: `_ResetVector`, `_SetupMMU`, optional embedded bootparam tags under `CONFIG_PARSE_BOOTPARAM`, and final jump to `KERNELOFFSET` or `CONFIG_KERNEL_LOAD_ADDRESS`.
Integration/risk/study: depends on `initialize_mmu` macro behavior and Xtensa windowed ABI state; the configuration split for in-kernel MMU init is important.
