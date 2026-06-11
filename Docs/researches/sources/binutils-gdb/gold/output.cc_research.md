# Research: sources/binutils-gdb/gold/output.cc

Source group: `group-000439-e35bece8a621`
Grouped report: `Docs/researches/groups/group-000439-e35bece8a621_research.md`

## `sources/binutils-gdb/gold/output.cc`
- Purpose: implementation of gold’s output-image construction. It manages ELF/file/section/program headers, reloc and GOT emission, output section layout, incremental patch-space handling, postprocessing buffers, and final file mapping/writing.
- Important symbols/configuration:
  - `gold_fallocate` chooses between `posix_fallocate`, `fallocate`, and `ftruncate`, gated by `--posix-fallocate`.
  - `Output_section_headers`, `Output_segment_headers`, and `Output_file_header` serialize ELF section/program/file headers with 32/64-bit and endianness-specialized template paths.
  - `Output_reloc<...>` is the core relocation writer. It supports global/local/section/target-specific/symbolless relocations, computes symbol indexes and output addresses, and sorts dynamic relocs for runtime efficiency.
  - `Output_data_reloc_base` sets relocation-section entry sizes and symtab/dynsym linkage policy.
  - `Output_data_group` rewrites ELF section-group members from input section indexes to output section indexes.
  - `Output_data_got` manages GOT entries, including global/local/TLS/PLT variants, reserved slots, incremental updates, and associated dynamic relocations.
  - `Output_data_dynamic` emits `.dynamic`, including `DT_NULL` padding via `spare_dynamic_tags`.
  - `Output_fill_debug_info` and `Output_fill_debug_line` synthesize valid filler records for holes in incremental debug sections.
  - `Output_section` is the main layout object for output sections: merges SHF_MERGE sections, handles relaxation, code-fill insertion, ordering/sorting, script extraction/reinsertion, patch space, lookup maps, and fixed-layout incremental updates.
  - `Output_segment` assigns virtual/file addresses to grouped output data, including PT_LOAD/PT_TLS/PT_GNU_RELRO rules and linker-script interactions.
  - `Output_file` abstracts the actual writable image, preferring mmap and falling back to anonymous memory plus final writeback.
- Dependencies:
  - Pulls in linker-wide state via `parameters`, `Target`, `Layout`, `Symbol_table`, `Relobj`, `Output_section`, and `Stringpool`.
  - Uses `elfcpp` writers/types extensively for ABI-accurate ELF encoding.
  - Uses target hooks heavily: code fill bytes, PLT/TLS address computation, custom relocation addends, dynamic tag custom values, ABI page size, endianness, machine flags, header adjustment.
  - Depends on OS facilities: `mmap`, `mremap`, `ftruncate`, `fallocate`, `stat`, `chmod`, `unlink`, with portability shims for missing APIs.
- Integration role:
  - This is the backend glue between linker layout decisions and the final ELF bytes on disk.
  - `Layout` decides membership/order; `Output_section` and `Output_segment` realize those decisions into offsets, addresses, fillers, and headers.
  - Target backends plug in through numerous callbacks to make generic writing logic produce target-correct GOT, reloc, TLS, and executable padding behavior.
  - Incremental linking is threaded throughout: fixed layouts, free lists, reserved GOT slots, debug-hole fillers, fallback errors when patch space is exhausted.
- Risks:
  - Address/offset state is subtle: many methods rely on staged calls (`pre_finalize_data_size`, `set_final_data_size`, `set_address_and_file_offset`, `reset_*`), so ordering bugs can misplace sections.
  - Incremental-update paths diverge significantly from full-link paths and use free-list allocation; patch exhaustion forces fallback.
  - Section sorting semantics are compatibility-driven and nontrivial (`crtbegin/crtend`, ctor/dtor priorities, `.text` prefix ordering, external section-order files).
  - Merge-section and relaxation lookup maps can be invalidated/rebuilt; stale assumptions here would break reloc/address translation.
  - File output has multiple backends (file-backed mmap, anonymous map, malloc fallback), so correctness depends on matching writeback/unmap behavior.
- Study notes:
  - Best reading order: `Output_file_header`/header writers, then `Output_section`, then `Output_segment`, then specialized emitters (`Output_reloc`, GOT, `.dynamic`).
  - For incremental-link behavior, focus on `set_fixed_layout`, `free_list_`, `patch_space_`, `Output_fill_debug_*`, and the many `parameters->incremental_*()` branches.
  - For ELF ABI details, the key serialization points are `write_header`, relocation `write`, GOT entry `write`, and dynamic entry `write`.
  - The file is template-heavy because gold emits multiple ELF class/endianness combinations from one code path, with explicit instantiations at the end.
