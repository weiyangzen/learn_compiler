# Research: sources/binutils-gdb/binutils/debug.h

Source group: `group-000156-b6b63285201c`
Grouped report: `Docs/researches/groups/group-000156-b6b63285201c_research.md`

## `sources/binutils-gdb/binutils/debug.h`

- Purpose: public interface for the generic debug information system implemented in `debug.c`.
- Important symbols:
  - Core enums:
    - `enum debug_type_kind`
    - `enum debug_var_kind`
    - `enum debug_parm_kind`
    - `enum debug_visibility`
  - Opaque handle typedefs:
    - `debug_type`, `debug_field`, `debug_baseclass`, `debug_method`, `debug_method_variant`
  - `struct debug_write_fns`: large callback vtable describing the writer-side stack protocol for types, declarations, functions, blocks, and line info.
  - Exported constructors and recorders:
    - `debug_init`, `debug_set_filename`, `debug_record_function`, `debug_record_variable`, etc.
    - `debug_make_*` family for all supported type and member forms.
    - query helpers like `debug_get_type_kind`, `debug_get_type_name`, `debug_get_fields`.
- Dependencies:
  - Relies on BFD scalar types like `bfd_vma` and `bfd_signed_vma`.
  - Assumes `bool` and `size_t` are available through prior includes in consumers.
- Integration role:
  - Defines the ABI between debug producers and debug writers inside binutils.
  - Encodes a stack-based writer protocol: many callbacks assume types were previously pushed in a specific order.
- Risks:
  - The callback contract is strict and stateful; a writer implementation that pops/pushes inconsistently will mis-serialize data.
  - Some comments admit incomplete semantics, especially function parameter typing and method/domain availability.
  - Opaque pointers hide structure layout, so consumers must use the accessor/constructor API correctly.
- Study notes:
  - Read the callback comments carefully; they are effectively the spec for implementing a backend writer.
  - This header is the right map for understanding the much denser `debug.c` implementation.
