# Research: sources/binutils-gdb/gold/incremental.h

Source group: `group-000435-e993c860d3ff`
Grouped report: `Docs/researches/groups/group-000435-e993c860d3ff_research.md`

## `sources/binutils-gdb/gold/incremental.h`
- Purpose: declares the incremental-linking data model, wire-format readers, and runtime abstractions used by `incremental.cc`.
- Important symbols/configuration:
  - Enums `Incremental_input_type`, `Incremental_input_flags`, and `Incremental_shlib_symbol_flags` define the serialized ABI for incremental metadata.
  - `Incremental_input_entry` is the base record for persisted inputs; derived classes are `Incremental_script_entry`, `Incremental_object_entry`, `Incremental_dynobj_entry`, and `Incremental_archive_entry`.
  - `Incremental_inputs` owns the outgoing incremental state for a link: input list, canonical command line, string pool, output sections, and relocation count.
  - Reader classes decode on-disk metadata:
    - `Incremental_inputs_reader<size, big_endian>`
    - `Incremental_global_symbol_reader<big_endian>`
    - `Incremental_symtab_reader<big_endian>`
    - `Incremental_relocs_reader<size, big_endian>`
    - `Incremental_got_plt_reader<big_endian>`
  - `Incremental_binary` is the abstract interface over an existing output file; `Sized_incremental_binary<size, big_endian>` is the ELF-sized implementation.
  - `Sized_relobj_incr` and `Sized_incr_dynobj` declare unchanged-object/dynobj adapters reused during incremental update.
  - `Incremental_library` wraps archive metadata recovered from prior incremental state.
- Dependencies visible here: `elfcpp_file.h`, `stringpool.h`, `fileread.h`, `output.h`, `archive.h`, plus forward declarations for symbols/layout/input arguments/work queue related types.
- Integration role:
  - Establishes the binary format contract for gold’s incremental sections, including fixed entry sizes and field placement.
  - Bridges serialized incremental metadata into the normal linker object model by making unchanged prior inputs look like `Object`/`Dynobj`/`Library_base` instances.
  - Supplies lightweight readers so the linker can inspect base-output metadata without reparsing full original inputs.
- Risks:
  - The format is tightly packed and offset-driven; any mismatch between constants here and writers in `incremental.cc` breaks compatibility.
  - Many APIs rely on callers honoring type preconditions (`gold_assert`-style discipline rather than defensive validation).
  - Ownership is raw-pointer based across `Incremental_inputs` and its entry lists; the header does not show comprehensive cleanup beyond the string pool.
  - Several object methods are declared only to satisfy base classes and are implemented as unreachable elsewhere, so consumers must stay on the intended incremental-only path.
- Study notes:
  - Treat this header as the schema for the `.gnu_incremental_*` sections.
  - `Incremental_inputs_reader::Incremental_input_entry_reader` is the most important decoding helper; it exposes per-input views for scripts, archives, objects, and shared libraries from one packed format.
  - The `Input_reader` proxy inside `Incremental_binary` hides size/endianness from higher layers.
