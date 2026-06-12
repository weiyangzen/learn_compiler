# Research: sources/cmake/Utilities/cmelf/elf32.h

## Purpose
This header defines 32-bit ELF ABI data types, structures, and accessor macros for consumers in `cmelf`. It is essentially a local copy of standard ELF layout definitions for 32-bit object, executable, and shared-library parsing.

## Important APIs/data structures
Core scalar types include `Elf32_Addr`, `Elf32_Off`, `Elf32_Word`, `Elf32_Sword`, `Elf32_Lword`, `Elf32_Size`, and `Elf32_Ssize`.

Major ABI structures defined here are:

- `Elf32_Ehdr` for the ELF file header
- `Elf32_Shdr` for section headers
- `Elf32_Phdr` for program headers
- `Elf32_Dyn` for dynamic table entries
- `Elf32_Rel` and `Elf32_Rela` for relocations
- `Elf32_Sym` for symbol table entries
- `Elf32_Verdef`, `Elf32_Verneed`, `Elf32_Verdaux`, `Elf32_Vernaux`, and `Elf32_Versym` for symbol versioning
- `Elf32_Move`, `Elf32_Cap`, `Elf32_Syminfo`, and `Elf32_Chdr` for less common ELF tables

Important macros include:

- `ELF32_R_SYM`, `ELF32_R_TYPE`, `ELF32_R_INFO`
- `ELF32_M_SYM`, `ELF32_M_SIZE`, `ELF32_M_INFO`
- `ELF32_ST_BIND`, `ELF32_ST_TYPE`, `ELF32_ST_INFO`, `ELF32_ST_VISIBILITY`

## Control flow
This file contains no executable control flow. Its role is declarative: consumer code reads bytes from an ELF file and overlays or copies them into these structures, then uses the macros to decompose packed fields such as relocation info or symbol binding/type bits.

The structure ordering and field widths are the functional behavior here, because downstream parsers depend on them matching the ELF32 ABI exactly.

## Dependencies
It includes `elf_common.h`, which supplies common ELF constants such as `EI_NIDENT`, `Elf_Note`, section/program type definitions, and other shared ABI values.

The header assumes fixed-width integer types are already available through the surrounding include chain.

## Integration points
This header is meant for any local ELF parser code in `cmelf` that needs 32-bit file layout definitions. It complements `elf64.h`; consumers choose one based on ELF class rather than architecture family alone.

Because it is a local vendored definition set, it also insulates the project from platform header differences.

## Risks
This kind of header is ABI-sensitive. Any accidental field reordering, type-width drift, or macro mistake would silently break downstream binary parsing.

The header encodes structure layout but not endianness handling. Consumers must still interpret on-disk values according to the ELF file's byte order rather than host endianness.

Since these are local copies of standard definitions, divergence from contemporary system headers or `elf_common.h` would create hard-to-diagnose parsing bugs.

## Test/build signals
There is no runtime code or test logic here. Validation comes from successful compilation of consuming ELF readers and from integration tests that parse real 32-bit ELF binaries correctly.

The BSD-2-Clause-FreeBSD provenance comment is also a maintenance signal that this file is adapted from a stable external definition source rather than authored ad hoc.
