# Research: sources/binutils-gdb/gold/reloc.cc

Source group: `group-000441-913097914167`
Grouped report: `Docs/researches/groups/group-000441-913097914167_research.md`

## `sources/binutils-gdb/gold/reloc.cc`

Purpose: implements relocation-task scheduling plus most of gold’s generic object relocation pipeline: reading relocation sections, GC/ICF preprocessing, scan-time GOT/PLT/incremental bookkeeping, section copying/decompression, actual relocation application, emit-relocs support, incremental reloc output, and split-stack fixups.

Important symbols/configuration:
- Task classes:
  - `Read_relocs`: file-locked read phase.
  - `Gc_process_relocs`: pre-scan graph construction for `--gc-sections`/ICF.
  - `Scan_relocs`: ordered relocation scan against symbol/layout state.
  - `Relocate_task`: final relocation/write pass, optionally gated by output-section writes.
- `Sized_relobj_file<size,big_endian>` methods:
  - `do_read_relocs`: collects `Section_relocs` metadata and local symbol table view.
  - `do_gc_process_relocs`: target callback for section reachability.
  - `do_scan_relocs`: target callback for GOT/PLT/COPY/etc., plus `emit_relocs_scan` and incremental accounting.
  - `do_relocate`, `write_sections`, `do_relocate_sections`, `relocate_section_range`: main copy-and-relocate pipeline.
  - `incremental_relocs_scan[_reltype]`, `incremental_relocs_write[_reltype]`: `.gnu_incremental_relocs` support.
  - `initialize_input_to_output_maps`, `free_input_to_output_maps`: merge-section relocation acceleration.
  - `split_stack_adjust[_reltype]`, `find_functions`: `-fsplit-stack` interop.
  - `reverse_words`: `.ctors` to `.init_array` reversal.
- Helper types:
  - `Read_multiple_compare` for batched file reads.
  - `Set_output_views` RAII wrapper to expose output views during relocation.
  - `Track_relocs<size,big_endian>` implementation at file end.
- Options materially changing behavior:
  - `gc_sections()`, `icf_enabled()`, `relocatable()`, `emit_relocs()`, incremental mode, `uses_split_stack()`, target hooks.

Dependencies:
- `layout`, `symtab`, `output`, `merge`, `object`, `target-reloc`, `icf`, `compressed_output`, `incremental`.
- Extensive target-specific delegation through `Sized_target<size,big_endian>` and `parameters->target()`.

Integration role:
- This is the core generic relocation engine beneath target-specific relocation logic. It stages data for target callbacks, manages section views and output offsets, and handles linker-wide features that cut across targets.

Risks:
- Many branches depend on subtle interactions between allocation state, relocatable links, emit-relocs, incremental mode, and special-offset sections like `.eh_frame`.
- Manual lifetime handling for `Read_relocs_data`, section views, local-symbol buffers, and object locks is dense; wrong ordering can leak memory or stall tasks.
- `write_sections` must keep raw-copy, decompression, postprocessing-buffer, and input/output-view cases coherent; this is a high-regression area.
- Incremental reloc handling for `SHT_REL` still uses `addend = 0` with a FIXME.
- Split-stack adjustment depends on target hooks plus function-symbol discovery by `STT_FUNC`; nonstandard function symbol types are explicitly noted as incomplete.

Study notes:
- The pipeline is: read relocs -> optional GC/ICF processing -> scan relocs -> write sections -> relocate sections -> emit incremental/local-symbol side data.
- `invalid_address` marks sections whose output offset must be computed per-relocation rather than by a fixed section base.
- Template instantiations at the end show the supported size/endian matrix and which methods are emitted concretely.
