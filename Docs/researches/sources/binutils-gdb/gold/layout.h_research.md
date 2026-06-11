# Research: sources/binutils-gdb/gold/layout.h

Source group: `group-000436-8d3198b57893`
Grouped report: `Docs/researches/groups/group-000436-8d3198b57893_research.md`

## `sources/binutils-gdb/gold/layout.h`
Purpose: public declaration surface for the layout subsystem. It defines the major layout abstractions, ordering enums, task classes, and the `Layout` API used by the rest of gold.

Important symbols/configuration:
- `Free_list`: interface for incremental free-space management, including `init`, `remove`, `allocate`, `set_min_hole_size`, iterators, and global stats.
- `Layout_task_runner`: workqueue runner that triggers final layout once inputs are known.
- `Kept_section`: bookkeeping object for COMDAT and `.gnu.linkonce` selection. Supports either single-section linkonce tracking or per-member COMDAT group tracking.
- `Output_section_order`: canonical ordering categories for loadable sections (`ORDER_INTERP`, dynamic-linker data, text variants, relro, TLS, data, BSS, notes, etc.). This enum is central to segment packing policy.
- `Layout`: main façade. Exposes APIs for section placement, incremental layout reuse, GNU property ingestion, note creation, dynamic-tag finishing, symbol/segment queries, write-out phases, and statistics.
- Nested/associated structures:
  - `Unique_segment_info` and `Section_segment_map` for plugin-driven unique segment mapping.
  - `Group_signature` for relocatable SHT_GROUP output.
  - `Section_name_mapping` tables for input->output section canonicalization.
  - `Compare_segments`, `Relaxation_debug_check`, `Gnu_property`.

Dependencies:
- Includes script, workqueue, object, dynobj, and stringpool headers directly; forward-declares most output/symbol/target types to keep the header lighter.
- Strongly shaped by ELF concepts from `elfcpp` and by task-system types (`Task`, `Task_function_runner`, `Task_token`).
- Public API exposes template entry points over ELF class/endianness (`layout`, `layout_reloc`, `layout_group`, `layout_eh_frame`, `add_to_gdb_index`, `init_fixed_output_section`).

Integration role:
- Defines the contract between input-file readers/targets/scripts and the concrete implementation in `layout.cc`.
- Central coordination object shared across linking phases: section discovery, dynamic linking setup, linker-script cooperation, incremental metadata, final emission.
- Task classes here describe how layout participates in the parallel workqueue during write-out and build-id generation.

Risks:
- `Layout` owns a very large mutable state surface; callers must respect phase ordering (before/after attaching sections, before/after finalize, after input sections, etc.).
- Manual ownership is pervasive (`new`/raw pointers, vectors of owning pointers, unions in `Kept_section`); destructor coverage is selective and correctness depends on wider program lifecycle.
- Template-heavy public API means target/format combinations are compiled in explicitly; unsupported size/endianness paths fall back to `gold_unreachable`.
- The header exposes many policy knobs indirectly through methods but not strong type constraints, so misuse is possible if call order assumptions are violated.

Study notes:
- Treat `Layout` as a state machine, not a passive data holder.
- The most important public entry points are `layout*` methods for ingestion, `finalize` for committing layout, and `write_*` methods for emission.
- `Output_section_order` is worth memorizing; many placement decisions in the implementation reduce to this enum.
- `align_address` at the end is the low-level alignment primitive reused throughout layout decisions.
