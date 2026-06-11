# Research: sources/bpf-next/arch/x86/include/asm/setup.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/setup.h`
- Main early x86 setup header. Defines command-line size/constants, boot parameter sizing, KASLR helpers, BRK reservation/allocation, startup entry prototypes, and platform early-setup hooks.
- Integration spans decompressor/bootloader handoff, early exception setup, memory layout, and architecture startup. Risks: early-boot assumptions are strict, several helpers depend on `_SETUP` / assembler context, and `RESERVE_BRK` is a linker-section contract, not a normal allocator.
