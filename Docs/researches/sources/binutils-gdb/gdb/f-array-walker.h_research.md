# Research: sources/binutils-gdb/gdb/f-array-walker.h

Source group: `group-000302-b150ebbeeefa`
Grouped report: `Docs/researches/groups/group-000302-b150ebbeeefa_research.md`

## `sources/binutils-gdb/gdb/f-array-walker.h`
- Purpose: provides reusable machinery for iterating multi-dimensional Fortran arrays, including negative-stride arrays and dynamic element types.
- Important symbols: `fortran_array_offset_calculator` computes per-dimension byte offsets from bounds and bit strides; `fortran_array_walker_base_impl` is a hook set for traversal customization; `fortran_array_walker<Impl>` drives recursion across dimensions and elements.
- Dependencies: relies on `gdbtypes.h` and `f-lang.h` helpers such as `check_typedef`, `get_discrete_bounds`, `type_length_units`, `calc_f77_array_dims`, `gdbarch_addressable_memory_unit_size`, `is_dynamic_type`, and `resolve_dynamic_type`.
- Integration role: shared traversal core for features that need consistent Fortran array semantics without duplicating dimension/bounds/stride logic. Visible consumers in this prompt are array repacking and array printing.
- Risks: `walk_1` takes `int offset` while computed offsets are `LONGEST`, so very large slices could narrow; negative-stride support intentionally works around GDB’s value model rather than representing native Fortran base-address semantics directly.
- Study notes: the base impl’s hook contract is the key abstraction; `continue_walking`, `process_dimension`, and `process_element` let callers add formatting, copying, or early-stop behavior while preserving one canonical traversal algorithm.
