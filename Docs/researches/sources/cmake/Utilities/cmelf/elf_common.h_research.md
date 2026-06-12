# Research: sources/cmake/Utilities/cmelf/elf_common.h

## Purpose
This header is a vendored catalog of ELF format constants and a small number of architecture-neutral data structures used by CMake's `cmelf` utility layer. Its job is to let local code parse or inspect ELF binaries without depending on the host system's libc or kernel headers. The file covers generic ELF identity fields, section and segment metadata, dynamic table tags, note types, symbol metadata, auxiliary vector tags, and a very large cross-architecture relocation number registry.

## Important APIs/data structures
- `Elf_Note` / `Elf_Nhdr`: note-section record header with `n_namesz`, `n_descsz`, and `n_type`.
- `Elf_GNU_Hash_Header`: header for GNU hash tables with bucket count, first symbol index, bloom word count, and shift constant.
- `IS_ELF(ehdr)`: macro-level validator for the four ELF magic bytes in `e_ident`.
- Constant families that drive all consumers:
  - `EI_*`, `ELFMAG*`, `ELFCLASS*`, `ELFDATA*`, `ELFOSABI_*`
  - `ET_*`, `EM_*`, `EF_*`
  - `SHN_*`, `SHT_*`, `SHF_*`
  - `PT_*`, `PF_*`
  - `DT_*`, `DF_*`, `DF_1_*`
  - `NT_*`, `GNU_PROPERTY_*`
  - `STB_*`, `STT_*`, `STV_*`, `VER_*`
  - `AT_*`
  - `R_*` relocation definitions for x86, x86_64, AArch64, ARM, IA-64, MIPS, PPC, PPC64, RISC-V, SPARC, and others.

## Control flow
This file has no runtime control flow. Its operational effect is compile-time:
- Include guards prevent duplicate definitions.
- `#ifndef LOCORE` gates the C struct typedefs so assembly contexts can still include the numeric constants.
- Consumers include the file, then switch on enums/macros while parsing ELF headers, section tables, dynamic sections, note payloads, or relocations.
- The only behavioral macro is `IS_ELF`, which expands to four byte comparisons.

## Dependencies
- Requires fixed-width integer typedefs such as `uint32_t`; the header assumes those are already available in the including translation unit or precompiled environment.
- No local includes are present, so integration depends on upstream code including integer type definitions first.
- Provenance is clearly FreeBSD-derived, which explains the density and breadth of OS/ABI and relocation constants.

## Integration points
- Any `cmelf` reader that decodes ELF headers, notes, symbol tables, GNU hash tables, dynamic tags, or relocations will rely on this header as its numeric vocabulary.
- The GNU hash header struct is the direct bridge for code reading `.gnu.hash`.
- The note-name and `NT_*` constants connect binary inspection code to core-dump and ABI-tag parsing.
- Architecture-specific relocation constants let one parser binary inspect foreign-architecture objects, which matters for build tooling that targets more than the host architecture.

## Risks
- The header is effectively a standards database; incorrect or stale values would silently corrupt higher-level parsing logic.
- It assumes integer typedef availability; a consumer that includes it before a type header can fail to compile.
- The file mixes generic, GNU, FreeBSD, Sun, OpenBSD, ARM, MIPS, and other vendor/OS extensions, so maintainers must avoid treating the whole set as universally applicable.
- Because most entries are macros, debugger visibility is poor and accidental macro name collisions are possible.

## Test/build signals
- Build signal: successful compilation of ELF-inspecting utilities is the first check, especially around `uint32_t` availability and `LOCORE` handling.
- Functional signal: any unit or integration test that parses known ELF binaries, GNU hash sections, notes, or relocations implicitly validates this header's numeric map.
- Maintenance signal: changes should be reviewed against ABI references because the file contains no executable self-test of its own.
