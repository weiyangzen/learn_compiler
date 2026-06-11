# Research: sources/binutils-gdb/gold/incremental-dump.cc

Source group: `group-000434-50db236f2439`
Grouped report: `Docs/researches/groups/group-000434-50db236f2439_research.md`

## `sources/binutils-gdb/gold/incremental-dump.cc`
Purpose: standalone debug/test utility for inspecting gold incremental-link metadata from an output file. It decodes `.gnu_incremental_inputs` and related auxiliary sections and prints a human-readable report.

Important symbols/configuration:
- `find_input_containing_global<size, big_endian>` maps a global-symbol-list offset back to its owning input entry and symbol index by scanning object/archive-member inputs.
- `dump_incremental_inputs<size, big_endian>` is the main decoder/printer. It:
  - validates presence/version of incremental metadata,
  - prints stored link command line,
  - dumps input-file records and per-type fields,
  - prints input sections and COMDAT groups,
  - opens ELF `.symtab`/`.strtab`,
  - correlates `.gnu_incremental_symtab` with main symtab globals,
  - prints per-input global symbols and relocation chains,
  - dumps recorded GOT/PLT ownership via `Incremental_got_plt_reader`,
  - prints unused archive symbols.
- `main` is thin: open `Output_file`, call `open_incremental_binary`, dispatch on `parameters->size_and_endianness()` to a template instantiation.

Dependencies:
- Incremental metadata readers from `incremental.h`: `Incremental_inputs_reader`, `Incremental_symtab_reader`, `Incremental_relocs_reader`, `Incremental_got_plt_reader`, `Sized_incremental_binary`.
- ELF parsing helpers from `elfcpp`, plus `Output_file`/gold file IO.
- Compile-time target macros (`HAVE_TARGET_32_LITTLE`, etc.) gate supported instantiations.

Integration role:
- Not part of the link path; this is an offline inspection tool for developers debugging incremental link state and format evolution.
- It exposes ABI-like details of gold’s incremental sections, including symbol chains, reloc backreferences, GOT/PLT descriptors, and input classification.

Risks:
- File header comments explicitly say it is incomplete and format-stability is not guaranteed.
- Many failures call `exit(1)` immediately; this is a diagnostic tool, not a robust library interface.
- The tool hardcodes incremental inputs version `2`; future format changes require updates here.
- It relies on `parameters->size_and_endianness()` for template dispatch, so correct global parameter initialization is assumed.

Study notes:
- Best read as a consumer of the incremental metadata schema: it shows how `.gnu_incremental_inputs`, `.gnu_incremental_symtab`, relocation tables, and GOT/PLT tracking are expected to line up.
- The “Global symbol table” dump is especially useful for understanding the linked-list style mapping from output globals back to contributing input symbols and their dynamic reloc records.
