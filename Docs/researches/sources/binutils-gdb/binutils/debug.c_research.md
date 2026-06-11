# Research: sources/binutils-gdb/binutils/debug.c

Source group: `group-000156-b6b63285201c`
Grouped report: `Docs/researches/groups/group-000156-b6b63285201c_research.md`

## `sources/binutils-gdb/binutils/debug.c`

- Purpose: implementation of a generic in-memory debug information model plus a writer interface. It records compilation units, files, types, functions, variables, blocks, and line tables, then serializes them through callback hooks.
- Important symbols/data model:
  - Central state: `struct debug_handle` stores current unit/file/function/block, line-write state, class-id bookkeeping, and recursion guards.
  - Namespace/object model:
    - `struct debug_namespace`, `struct debug_name`
    - object kinds: types, tags, variables, functions, integer/float/typed constants
  - Type model:
    - `struct debug_type_s` tagged by `enum debug_type_kind`
    - supports indirect, named, tagged, pointer/reference, function/method, arrays/ranges/sets, struct/class/union/enum, const/volatile
  - Recording API implementations:
    - `debug_set_filename`, `debug_start_source`
    - `debug_record_function`, `debug_record_parameter`, `debug_start_block`, `debug_end_block`, `debug_record_line`
    - `debug_record_variable`, `debug_record_*_const`
    - many `debug_make_*` constructors for types and members
  - Serialization path:
    - `debug_write()` walks compilation units and calls a `debug_write_fns` vtable
    - helpers: `debug_write_name`, `debug_write_type`, `debug_write_class_type`, `debug_write_function`, `debug_write_block`, `debug_write_linenos`
  - Type comparison/dedup:
    - `debug_set_class_id`, `debug_type_samep`, `debug_class_type_samep`
    - used to assign stable IDs to structurally identical class/struct definitions during a single write.
- Dependencies:
  - Uses BFD allocation (`bfd_xalloc`) as the memory arena.
  - Uses `filename_cmp` from `filenames.h`, diagnostics from `bucomm.h`, and type declarations from `debug.h`.
- Integration role:
  - Acts as the internal interchange format between debug info readers and format-specific writers.
  - Writer callbacks make it format-agnostic; the core code only manages structure, ordering, and recursion handling.
- Risks:
  - Memory lifetime is tied to the BFD allocator; there is no fine-grained free path.
  - Several features are explicitly unimplemented and return errors: common blocks and labels.
  - Some comments note known semantic uncertainty, especially namespace/tag scoping rules and nested functions.
  - `debug_record_line` stores fixed-size chunks of 10 entries per node; simple but potentially space-inefficient.
  - Equality logic is structural and recursive; correctness depends on recursion guards and can be subtle around aliases/tags/typedefs.
- Study notes:
  - The writer contract in `debug.h` is essential to understand `debug_write_type()` stack discipline.
  - `debug_get_real_type()` is the key unwrapping function for indirect/named/tagged types.
  - If studying ABI/debug emission behavior, focus on class IDs, field/base/method serialization order, and line emission relative to block/function boundaries.
