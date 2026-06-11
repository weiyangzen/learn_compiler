# Research: sources/bpf-next/arch/alpha/include/asm/setup.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/setup.h`
Purpose: boot/kernel placement constants and boot parameter block layout. Key symbols: `KERNEL_START_PHYS`, `KERNEL_START`, `SWAPPER_PGD`, `COMMAND_LINE`, `INITRD_START/SIZE`. Depends on `PAGE_OFFSET` and `absolute_pointer()` semantics from included uapi. Role: early boot memory map contract between bootloader and kernel. Risks/study: `KERNEL_START_PHYS` changes under `CONFIG_ALPHA_LEGACY_START_ADDRESS`; comments call out Wildfire/Titan/Marvel requirements.
