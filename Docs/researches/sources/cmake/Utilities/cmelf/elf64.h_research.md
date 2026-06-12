# Research: sources/cmake/Utilities/cmelf/elf64.h

## Purpose
This header defines 64-bit ELF ABI data types, structures, and accessor macros for `cmelf` consumers. It mirrors the role of `elf32.h` but for ELF64 object layout, including 64-bit offsets, addresses, section fields, and relocation packing.

## Important APIs/data structures
Core scalar types include `Elf64_Addr`, `Elf64_Off`, `Elf64_Word`, `Elf64_Xword`, `Elf64_Sxword`, `Elf64_Lword`, `Elf64_Size`, and `Elf64_Ssize`.

Major structures are:

- `Elf64_Ehdr`
- `Elf64_Shdr`
- `Elf64_Phdr`
- `Elf64_Dyn`
- `Elf64_Rel` and `Elf64_Rela`
- `Elf64_Sym`
- `Elf64_Verdef`, `Elf64_Verneed`, `Elf64_Verdaux`, `Elf64_Vernaux`, and `Elf64_Versym`
- `Elf64_Move`, `Elf64_Cap`, `Elf64_Syminfo`, and `Elf64_Chdr`

Important bitfield helpers include:

- `ELF64_R_SYM`, `ELF64_R_TYPE`, `ELF64_R_INFO`
- `ELF64_R_TYPE_DATA`, `ELF64_R_TYPE_ID`, `ELF64_R_TYPE_INFO`
- `ELF64_M_SYM`, `ELF64_M_SIZE`, `ELF64_M_INFO`
- `ELF64_ST_BIND`, `ELF64_ST_TYPE`, `ELF64_ST_INFO`, `ELF64_ST_VISIBILITY`

Compared with ELF32, some structure field ordering differs materially, such as `Elf64_Phdr` placing `p_flags` before offsets/addresses and `Elf64_Sym` placing `st_info`, `st_other`, and `st_shndx` before `st_value` and `st_size`.

## Control flow
Like `elf32.h`, this file is declarative only. Downstream parsers use these structure definitions and macros to interpret bytes from ELF64 files and unpack mixed-value fields.

The practical "flow" is ABI interpretation: parse the ELF header, locate section/program tables, read symbol/relocation/version tables, and decode composite fields with the provided macros.

## Dependencies
It includes `elf_common.h` for shared ELF constants and note definitions.

It also assumes fixed-width integer types are available via the surrounding toolchain headers.

## Integration points
This header is the ELF64 companion to `elf32.h`. Consumers in `cmelf` can switch on ELF class and then operate on the correct structure family without relying on platform-specific system headers.

The relocation-type helper macros suggest integration with architectures that use split relocation subtype encoding inside the 64-bit `r_info` field.

## Risks
The main risk is ABI drift: field order and widths must match the ELF64 specification exactly. Small mistakes would compile cleanly but corrupt binary analysis.

Consumers must separately handle endianness, alignment, and bounds checking. This header only defines layouts and packing helpers.

Because some 64-bit ELF details are architecture-specific despite a shared base ABI, downstream code must avoid assuming these common definitions are sufficient for machine-dependent relocation semantics.

## Test/build signals
There is no executable logic here. Validation is indirect, through consumers successfully parsing known-good ELF64 binaries and matching expected headers, symbols, relocations, and version tables.

The FreeBSD-origin provenance comment is again a signal that the definitions were imported from a mature external source.
