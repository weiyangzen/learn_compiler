# Research: sources/bpf-next/arch/mips/boot/tools/relocs.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/boot/tools/relocs.c`
- Purpose: shared implementation for extracting MIPS kernel relocations from ELF32/ELF64 `vmlinux`, encoding them into a compact relocation table, optionally emitting assembly/raw binary, and optionally deleting relocation section payloads from the ELF.
- Important symbols: `struct section` caches decoded section/symbol/relocation/string tables; `read_ehdr()/read_shdrs()/read_strtabs()/read_symtabs()/read_relocs()` fully parse ELF metadata with endian conversion; `walk_relocs()` iterates allocatable relocation sections excluding `__ex_table`; `do_reloc()` filters supported MIPS relocation types and records relocatable offsets via `add_reloc()`; `emit_relocs()` writes table entries into `.data.reloc` and checks reserved size.
- Dependencies/integration: parameterized by macros from `relocs_32.c` / `relocs_64.c` (`ELF_BITS`, `SHT_REL_TYPE`, `ELF_R_*` accessors, machine/class values); uses regex filtering from `relocs.h`; writes relocation entries expected by the MIPS self-relocating boot path.
- Risks: strong assumptions about section presence (`.text`, `.data.reloc`, `SHT_SYMTAB`/`SHT_STRTAB` linkage); relocation encoding stores offset>>2 in 24 bits, so kernel image size is capped; unsupported relocation kinds are fatal; `remove_relocs()` mutates the ELF in place.
- Study notes: 64-bit MIPS uses custom `Elf64_Mips_Rela` field extraction, because only the symbol-index portion is endian-converted; regex skip list currently only suppresses `__crc_` symbols.
