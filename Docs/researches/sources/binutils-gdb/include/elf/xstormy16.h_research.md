# Research: sources/binutils-gdb/include/elf/xstormy16.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/elf/xstormy16.h`
Purpose: small ELF ABI header for XSTORMY16 relocations and linked-address space tagging. Important symbols: relocation enum covers absolute, PC-relative, split high/low, function-pointer, and GNU vtable entries; `XSTORMY16_DATA_MASK/VALUE` and `XSTORMY16_INSN_MASK/VALUE` define how linked addresses distinguish data from instruction space. Dependency is `elf/reloc-macros.h`; the comment explicitly ties these constants to linker emulation params in `ld/emulparams/elf32xstormy16.sh`. Integration role: tools need the masks to decide whether a symbol/address denotes code or data after link. Risk: the address-space discrimination is policy, not generic ELF behavior, so downstream code must not assume ordinary flat addresses.
