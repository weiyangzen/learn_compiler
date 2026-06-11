# Research: sources/binutils-gdb/ld/emulparams/elf32bmip.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32bmip.sh`
Purpose: Core 32-bit big-endian MIPS ELF configuration. Key config: format triplet, conditional `DATA_ADDR`, MIPS-specific readonly sections (`.MIPS.abiflags`, `.reginfo`, `.MIPS.xhash`), dynamic reloc collation into `.rel.dyn`, `_gp` placement, `.got/.got.plt` handling with RELRO split, small-data sections, magic symbols, debug sections, shared/PIE generation, `EXTRA_EM_FILE=mipself`. Dependencies/integration: major base reused by many MIPS variants. Risks/study: MIPS GOT/GP rules and RELRO split are central ABI/layout behavior; comments explain why `.got.plt` is kept separate.
