# Research: sources/binutils-gdb/gold/incremental.cc

Source group: `group-000435-e993c860d3ff`
Grouped report: `Docs/researches/groups/group-000435-e993c860d3ff_research.md`

## `sources/binutils-gdb/gold/incremental.cc`
- Purpose: implements gold’s incremental-linking pipeline around ELF metadata sections `.gnu_incremental_inputs`, `.gnu_incremental_symtab`, `.gnu_incremental_relocs`, and `.gnu_incremental_got_plt`. It both reads prior incremental state from an existing output and regenerates/writes fresh state for the next link.
- Important symbols/configuration:
  - `INCREMENTAL_LINK_VERSION = 2` gates compatibility; version 2 adds 8-byte-alignment padding.
  - `Output_section_incremental_inputs<size, big_endian>` serializes incremental metadata, sizes sections, writes headers/input entries/info blocks/symtab/GOT-PLT state.
  - `open_incremental_binary` and `make_sized_incremental_binary` validate the existing output as ELF, select the target, and instantiate `Sized_incremental_binary<32|64, endian>`.
  - `can_incremental_update` defines which section types may be edited in place.
  - `Sized_incremental_binary::*` methods drive validation (`do_check_inputs`), layout reuse (`do_init_layout`, `do_reserve_layout`), GOT/PLT reuse, COPY reloc emission, and reapplication of incremental relocations.
  - `Sized_relobj_incr` and `Sized_incr_dynobj` model unchanged relocatable/shared inputs whose contents are reused from the base output file.
- Dependencies visible here: `elfcpp` for ELF parsing/swapping, `Output_file`/`Layout`/`Output_section` for layout and file views, `Symbol_table` and `Symbol`, target hooks via `parameters->target()` / `Sized_target`, plus archive/script/object abstractions from `archive.h`, `object.h`, `script.h`.
- Integration role:
  - Reads old incremental metadata, maps it back to current command-line inputs, and decides whether incremental update is legal.
  - Reconstructs unchanged input objects from prior output instead of rereading original files.
  - Persists enough state about symbols, sections, COMDATs, archive members, scripts, GOT/PLT, and relocations so the next run can patch rather than fully relink.
- Risks:
  - Compatibility is strict: command-line canonicalization, metadata version, or script mtime drift forces full relink.
  - Change detection is mtime-based only in visible code; no content hashing is present.
  - Several corruption checks are `gold_assert`/`gold_unreachable`, so malformed metadata may be debug-build-fatal rather than gracefully rejected.
  - Multiple `FIXME`s indicate incomplete support, notably local dynsym indexes and GOT addend handling for some targets/symbol forms.
  - `Sized_relobj_incr::do_relocate` calls `write_output_view(off, len, view)` with a section-relative `off`, unlike other file-offset writes; if `write_output_view` semantics matter beyond being a no-op, this is a fragile point.
  - Manual ownership is pervasive (`new`, raw pointers, copied buffers); lifetime is managed conventionally, not defensively.
- Study notes:
  - The file has two halves: metadata I/O (`Output_section_incremental_inputs`, readers/writers) and reused-input object models (`Sized_relobj_incr`, `Sized_incr_dynobj`).
  - The linked-list scheme in `.gnu_incremental_symtab` is central: each output global symbol points to per-object symbol records, which in turn point to relocation ranges in `.gnu_incremental_relocs`.
  - Script and archive handling matter because incremental legality and object provenance are preserved at input-entry granularity, not just object-file granularity.
  - No tests are visible in this work item.
