# Research: sources/binutils-gdb/gprofng/src/Elf.h

Source group: `group-000467-b6b28dd2377f`
Grouped report: `Docs/researches/groups/group-000467-b6b28dd2377f_research.md`

## `sources/binutils-gdb/gprofng/src/Elf.h`
- Purpose: public interface and lightweight local ELF data definitions for the `Elf` reader implementation.
- Important symbols/configuration: defines `SHF_SUNW_ABSENT`, local `SEC_DECOMPRESSED`, ancillary tags `ANC_SUNW_*`, `Elf_Data`, and the `Elf::Elf_status` error enum. Inline helpers expose checksum normalization, endianness (`is_Intel()`), ELF class, and datatype.
- Dependencies: imports BFD/ELF internal headers plus project `Data_window` and `Emsg`; forward-declares `DbeFile`, `DwrSec`, `Symbol`, `Vector`, `Map`.
- Integration role: makes `Elf` both a byte-window (`Data_window`) and message source (`DbeMessages`), with public state for discovered debug/ancillary files and discovered section indices used elsewhere in the profiler.
- Risks: many mutable fields are public (`status`, `ancillary_files`, section indices, `dwarf`), so callers can observe or alter partially initialized state; ownership rules are implicit rather than encoded in types.
- Study notes: `Elf64_Dyn` and `Elf64_Ancillary` are intentionally opaque here and concretized in `Elf.cc`; this header is the ABI surface consumers use to read sections, symbols, and debug-link relationships.
