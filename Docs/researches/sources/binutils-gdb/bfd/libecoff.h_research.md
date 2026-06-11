# Research: sources/binutils-gdb/bfd/libecoff.h

Source group: `group-000140-afe64ddafadb`
Grouped report: `Docs/researches/groups/group-000140-afe64ddafadb_research.md`

## `sources/binutils-gdb/bfd/libecoff.h`
- Private ECOFF backend header layering ECOFF-specific state and hooks on top of generic COFF support. It defines both constant backend capabilities (`struct ecoff_backend_data`) and per-file mutable state (`ecoff_data_type`).
- Important symbols/configuration: `ecoff_backend_data` embeds `bfd_coff_backend_data` as its first field, then adds ECOFF-specific archive, relocation, header-adjustment, constructor, and debug-swap configuration; `ECOFF_NO_LONG_SECTION_NAMES` explicitly disables COFF-style long section names. `ecoff_data_type` tracks GP-related state (`gp`, `gp_size`), text range, register masks, ECOFF debug info, canonical symbols, linker mappings, `.rdata` placement, and MIPS `REFHI/REFLO` pairing via `mips_refhi_list`.
- Integration role: this header shows ECOFF is implemented as “COFF plus extra policy.” Generic COFF code can still operate because the backend data begins with `bfd_coff_backend_data`, while ECOFF-specific readers/linkers/debuggers consume the extra fields and hooks. Archive and symbol APIs are also wired into generic BFD jump-table conventions through many `_bfd_ecoff_*` declarations/macros.
- Dependencies: `bfdlink.h`, `coff/ecoff.h`, `hidden.h`, generic COFF backend types, ECOFF debug data types (`ecoff_debug_info`, `ecoff_debug_swap`, `FDR`, `EXTR`, `TIR`, `RNDXR`), and standard BFD symbol/section/link abstractions.
- Risks: GP optimization/state is format- and architecture-sensitive; `rdata_in_text` exists both in backend constants and per-file state, so timing matters; relocation processing relies on backend hooks plus extra pairing state for MIPS high/low relocs; debug info and canonical symbol handling are specialized and easy to desynchronize from raw symbol tables.
- Study notes: the main conceptual anchors are “embedded COFF backend,” “GP-aware relocation/linking,” and “ECOFF symbolic debug info.” Follow `_bfd_ecoff_mkobject`, `_bfd_ecoff_slurp_symbolic_info`, and the link/hash entry types to understand runtime flow.
