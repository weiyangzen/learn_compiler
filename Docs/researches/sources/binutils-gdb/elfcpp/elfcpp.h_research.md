# Research: sources/binutils-gdb/elfcpp/elfcpp.h

Source group: `group-000169-90ec7380e1b3`
Grouped report: `Docs/researches/groups/group-000169-90ec7380e1b3_research.md`

## `sources/binutils-gdb/elfcpp/elfcpp.h`
- Purpose: primary public `elfcpp` API for ELF constants, typed field helpers, and zero-copy accessor/writer wrappers over raw ELF bytes.
- Important symbols: fixed types (`Elf_Half`, `Elf_Word`, `Elf_Xword`), class-dependent `Elf_types<32/64>`, large enum surface for ELF headers/sections/program headers/dynamic tags, bitfield helpers (`elf_st_bind`, `elf_st_type`, `elf_r_sym`, `elf_r_type`, `elf_r_info`), `Elf_sizes<size>`, and accessor/writer classes like `Ehdr`, `Shdr`, `Phdr`, `Sym`, `Rel[a]`, `Dyn`, `Verdef`, plus MIPS64-special relocation layouts.
- Dependencies: includes [`elfcpp_swap.h`](sources/binutils-gdb/elfcpp/elfcpp_swap.h) for endian conversion and then [`elfcpp_internal.h`](sources/binutils-gdb/elfcpp/elfcpp_internal.h) for raw struct layouts; `File`-accepting constructors require an external file abstraction with `view()` and `Location`.
- Integration role: this is the ABI boundary used by higher-level readers/linkers to interpret mapped ELF bytes without copying, while hiding on-disk struct layouts behind typed getters/setters.
- Risks: extensive `reinterpret_cast`-based parsing assumes the backing buffer is suitably aligned and valid for the accessor lifetime; several constructors rely on `File::view(...).data()` staying alive through immediate use. The `Chdr`/`Chdr_write` `ch_type` conversion uses `Convert<size,...>` even though `ch_type` is a 32-bit field, which is suspicious for 64-bit opposite-endian cases. `Chdr_write::put_ch_reserved` is only specialized for 64-bit, so 32-bit callers must avoid it.
- Study notes: most writer methods use the same `convert_host` path as readers because byte-swap is involutive; architecture-specific behavior is mostly expressed through enums here, except MIPS64 reloc layout special cases.
