# Research: sources/binutils-gdb/bfd/coffcode.h

Source group: `group-000092-810fcc13f697`
Grouped report: `Docs/researches/groups/group-000092-810fcc13f697_research.md`

## `sources/binutils-gdb/bfd/coffcode.h`

Purpose: this header is the generic executable implementation body for most COFF BFD backends. Target-specific `.c` files include it after defining format macros, so it acts as a template that supplies common COFF object reading/writing, section flag mapping, symbol/reloc/lineno handling, backend hook tables, and target vector construction.

Important symbols/configuration:
- `combined_entry_type` and `coff_symbol_type` are the hidden/native symbol representations behind public `asymbol`s. They preserve aux entries, fixup state (`fix_tag`, `fix_end`, `fix_scnlen`, `fix_value`, `fix_line`), and line-number attachment.
- `bfd_coff_backend_data` is the core per-target vtable/config block: swap routines, structure sizes, long filename/section-name policy, alignment defaults, symbol/debug behavior, relocation hooks, section-file-position logic, linker hooks, and PE/XCOFF special handlers.
- Long section name support is macro-driven via `COFF_LONG_SECTION_NAMES`, `COFF_ENABLE_LONG_SECTION_NAMES`, `COFF_LONG_SECTION_NAMES_SETTER`, and `COFF_DEFAULT_LONG_SECTION_NAMES`. Runtime state lives in `coff_data(abfd)->long_section_names`.
- Section flag conversion is centralized in `sec_to_styp_flags` and `styp_to_sec_flags`, with major PE vs non-PE divergence and optional extensions like `COFF_SUPPORT_GNU_LINKONCE`, `COFF_ALIGN_IN_SECTION_HEADER`, `COFF_ENCODE_ALIGNMENT`, and target-specific `STYP_*` / `IMAGE_SCN_*` bits.
- Backend tables `bfd_coff_std_swap_table`, `ticoff0_swap_table`, `ticoff1_swap_table`, and `bigobj_swap_table` package the hook implementations and format constants. The `CREATE_*_COFF_TARGET_VEC` macros generate final `bfd_target` definitions.

Dependencies visible here:
- Includes `libiberty.h`, `string.h`, and either `peicode.h` or `coffswap.h`.
- Heavily depends on BFD core types/APIs/macros: `bfd`, `asection`, `asymbol`, `arelent`, `bfd_alloc/zalloc`, `bfd_seek/read/write`, `bfd_default_set_arch_mach`, `_bfd_error_handler`, section/symbol flag bits, and linker helpers.
- Uses target-provided macros and constants defined elsewhere: machine magics (`I386MAGIC`, `ARMMAGIC`, etc.), storage classes (`C_EXT`, `C_STAT`, ...), relocation mapping macros (`RTYPE2HOWTO`, `SELECT_RELOC`, `RELOC_PROCESSING`), alignment codecs, and optional target hooks.

Integration role:
- Object ingestion path: `coff_bad_format_hook` -> `coff_mkobject_hook` -> `coff_set_arch_mach_hook` -> `styp_to_sec_flags` / `coff_set_alignment_hook` -> `coff_slurp_symbol_table` / `coff_slurp_line_table` / `coff_slurp_reloc_table`.
- Object emission path: `coff_compute_section_file_positions` -> `coff_write_symbols` / `coff_write_linenumbers` / `coff_write_relocs` -> `coff_write_object_contents`, plus PE checksum application and COMDAT rewriting where enabled.
- Link-time integration is conditional: if a backend defines `coff_relocate_section`, this file wires in optimized COFF linker hooks; otherwise it falls back to generic BFD linking.

Key implementation areas:
- PE-specific code handles COMDAT extraction from symbol tables (`fill_comdat_hash`, `handle_COMDAT`), PE section flag translation, virtual size bookkeeping, relocation overflow records, and image checksum generation.
- XCOFF/RS6000 branches handle csect aux entries, `.debug` synthesis, overflow section headers (`.ovrflo`), TOC/a.out extended fields, and special symbol/line semantics.
- Bigobj support swaps widened file and symbol headers and lifts max section counts via `bigobj_swap_table`.

Risks and sharp edges:
- This file is macro-fragile by design: correctness depends on many target-provided definitions, and small mismatches can silently change on-disk ABI.
- The section-flag mapping functions must stay mirrored; comments explicitly warn that divergence between `sec_to_styp_flags` and `styp_to_sec_flags` can create round-trip bugs.
- Several PE/XCOFF behaviors depend on symbol-table side channels rather than section headers alone, especially COMDAT and overflow reloc counts.
- There are multiple legacy/unsafe-looking patterns: pointer stuffing into integer/name fields, extensive conditional compilation, `abort()` on impossible allocation states in some PE paths, and warning-driven recovery from malformed inputs.
- File size and overflow handling is partial but critical: string table growth, relocation overflow encodings, lineno/reloc count expansions, and bigobj section-count limits are all easy failure points.

Study notes:
- Read this as a framework, not a standalone module: first identify which macros a specific backend defines before interpreting behavior.
- The most important control surfaces for a new COFF variant are the swap routines, machine magic handling, section-flag translation, relocation howto mapping, and backend table initialization.
- For understanding data flow, trace four functions first: `coff_mkobject_hook`, `coff_slurp_symbol_table`, `coff_compute_section_file_positions`, and `coff_write_object_contents`.
- PE and non-PE logic meaningfully diverge; treating PE as “just another COFF” here will miss COMDAT, alignment, discardability, and checksum semantics.
