# Research: sources/binutils-gdb/include/elf/ip2k.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/ip2k.h`
Purpose: IP2K relocation header plus address-space discriminator constants for code/data/stack mapping. Important symbols are relocations like `R_IP2K_BANK`, `ADDR16CJP`, `PAGE3`, `LO8DATA`/`HI8INSN`, and masks/values `IP2K_DATA_MASK`, `IP2K_INSN_VALUE`, `IP2K_STACK_VALUE`, `IP2K_STACK_SIZE`. Dependencies/integration: includes `elf/reloc-macros.h`; comments tie the discriminator encoding to linker emulation parameters. Risks/study notes: address interpretation depends on high-bit tagging rather than flat addressing, so symbol classification is part of the ABI.
