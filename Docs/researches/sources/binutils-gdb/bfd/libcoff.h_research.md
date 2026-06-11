# Research: sources/binutils-gdb/bfd/libcoff.h

Source group: `group-000140-afe64ddafadb`
Grouped report: `Docs/researches/groups/group-000140-afe64ddafadb_research.md`

## `sources/binutils-gdb/bfd/libcoff.h`
- Generated private COFF header produced from `libcoff-in.h` and `coffcode.h`. It contains everything from `libcoff-in.h` plus the canonical COFF symbol/container types and the `bfd_coff_backend_data` vtable used by target-specific COFF backends.
- Important symbols/configuration: `combined_entry_type` captures raw/internal symbol-or-aux entries plus fixup flags (`fix_tag`, `fix_end`, `fix_scnlen`, `fix_value`, `fix_line`); `coff_symbol_type` is the concrete canonical symbol wrapper; `enum coff_symbol_classification` classifies globals/common/local/PE-section symbols. `bfd_coff_backend_data` is the key backend contract: swap hooks, size constants, long-name policy, section-flag hooks, symbol-table slurping, relocation handling, final-link hooks, and pdata printing.
- Integration role: this is the dispatch surface generic COFF code uses to adapt to target variants. Macros like `bfd_coff_swap_sym_in`, `bfd_coff_relocate_section`, `bfd_coff_rtype_to_howto`, `bfd_coff_compute_section_file_positions`, and `bfd_pei_p` turn backend_data into a pseudo-vtable without function-call boilerplate in callers.
- Dependencies: same as `libcoff-in.h`, plus `coffcode.h`-derived internal COFF symbol/aux representations and section header semantics. It also depends on BFD target vectors exposing `backend_data` with this exact layout.
- Risks: generated file should not be edited; macro wrappers hide a likely typo/fragility point in `bfd_coff_adjust_symndx`, whose macro body references `abfd` although the macro parameter is named `obfd`; backend_data layout is ABI-sensitive inside BFD and errors in hook wiring can corrupt symbol or relocation interpretation.
- Study notes: use `libcoff-in.h` for conceptual structure and `libcoff.h` when you need the full backend interface. For tracing behavior, start from a `bfd_coff_*` macro, identify the backend hook, then the generic fallback or target override.
