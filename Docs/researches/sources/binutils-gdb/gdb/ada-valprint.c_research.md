# Research: sources/binutils-gdb/gdb/ada-valprint.c

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/ada-valprint.c`
Purpose: Ada-specific value printer, formatting runtime values in Ada syntax rather than default C-style GDB output.

Important symbols/configuration:
- Scalar/number printing: `ada_print_scalar`, `ada_value_print_num`, `ada_val_print_enum`, `ada_print_floating`.
- Composite printers: `ada_value_print_array`, `ada_val_print_struct_union`, packed-array helper `val_print_packed_array_elements`.
- Reference/pointer logic: `ada_value_print_ptr`, `ada_val_print_ref`.
- Entry points: `ada_value_print_inner` and `ada_value_print`.

Dependencies/integration:
- Leans on Ada decode/fixup helpers: array descriptors, packed arrays, tagged types, dynamic type resolution, variant selection, aligned values.
- Uses generic GDB printing infrastructure (`common_val_print`, `value_print_array_elements`, annotations, styles).
- Complements `ada-typeprint.c`: one prints types, this prints values.

Risks:
- Many special cases exist for GNAT encodings (`System.Address` as int, tagged types at base address, array descriptors, packed bitfields).
- Some formatting decisions are Ada-specific but layered over generic GDB printing; mismatched type normalization can produce confusing output.
- `ada_print_floating` rewrites generic float strings heuristically, so unusual backend formats may not normalize perfectly.

Study notes:
- The first major split is decoded/dynamic Ada view vs raw GDB `value`.
- Packed arrays, fat pointers, references, and tagged records are the high-complexity paths worth tracing first.
