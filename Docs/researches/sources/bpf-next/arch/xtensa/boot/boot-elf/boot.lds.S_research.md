# Research: sources/bpf-next/arch/xtensa/boot/boot-elf/boot.lds.S

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/boot/boot-elf/boot.lds.S`
Purpose: linker script for Xtensa ELF boot image.
Key pieces: places reset vector at `XCHAL_RESET_VECTOR_VADDR`; embeds raw kernel image at `KERNELOFFSET` but loads it from `CONFIG_KERNEL_LOAD_ADDRESS`; lays out `.bss` after image.
Integration/risk/study: boot-time address duality (`VMA` vs `AT(...)`) is the central study point; mistakes here break reset execution or kernel image discovery.
