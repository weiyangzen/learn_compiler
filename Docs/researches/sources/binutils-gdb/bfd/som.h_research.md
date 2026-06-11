# Research: sources/binutils-gdb/bfd/som.h

Source group: `group-000149-15d60a3f4ca4`
Grouped report: `Docs/researches/groups/group-000149-15d60a3f4ca4_research.md`

## `sources/binutils-gdb/bfd/som.h`
Purpose: internal SOM backend declarations and private data layout shared by `som.c` and SOM-aware producers like GAS.

Important symbols/configuration:
- `som_symbol_type`: extends `asymbol` with SOM type, PA-RISC arg reloc/privilege data, symbol-table index, relocation frequency, and string-table offset.
- `som_exec_data`: copied private executable metadata (`system_id`, `exec_flags`, `version_id`) used across objcopy/strip.
- `somdata` / `som_data_struct`: per-BFD SOM private state, including headers, saved sym/string tables, file offsets, sorted symbols, and line info.
- `som_copyable_section_data_struct` and `som_section_data_struct`: per-section private data for SOM-only fields, relocation stream caching, and generated space/subspace dictionaries.
- Macros like `obj_som_*`, `som_section_data`, `som_symbol_data` centralize access to private storage.
- Relocation aliases (`R_HPPA_*`) map generic HPPA/GAS concepts to SOM relocation codes.

Dependencies and integration:
- Pulls in `libhppa.h` plus SOM ABI headers (`som/aout.h`, `som/lst.h`, `som/internal.h`).
- Exposes the backend entry points used by assemblers and BFD clients: section/subsection attribute setters, symbol type setter, aux-header attachment, compilation-unit attachment, relocation generation, and SOM-symbol-to-section mapping.

Integration role:
- Defines the contract between generic BFD objects and SOM-specific metadata that cannot fit in base `asection`/`asymbol`.
- Enables code sharing with GAS by mirroring ELF-style `tc_data` usage and by publishing relocation alias macros.

Risks:
- `som_symbol_data(symbol)` is a raw cast, so callers must ensure symbols are actually `som_symbol_type`.
- Bitfields in `som_copyable_section_data_struct` encode ABI-significant state; silent truncation or copying errors would corrupt emitted SOM metadata.
- Private data ownership is split between objalloc-backed BFD allocations and malloc/free paths in `som.c`, so lifecycle assumptions matter.

Study notes:
- Read this file before `som.c`; it defines the private-memory model that most backend logic mutates.
- The relocation aliases clarify how “generic HPPA” relocations get lowered into SOM-specific fixups.
