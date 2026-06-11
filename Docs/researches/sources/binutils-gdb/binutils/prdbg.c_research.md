# Research: sources/binutils-gdb/binutils/prdbg.c

Source group: `group-000161-3787209624bc`
Grouped report: `Docs/researches/groups/group-000161-3787209624bc_research.md`

## `sources/binutils-gdb/binutils/prdbg.c`
- Purpose: Renderer from Binutils’ generic debug IR into either human-readable pseudo-C declarations or tags-style output. It supplies callback tables consumed by `debug_write()`.
- Important symbols/configuration: `struct pr_handle` carries output stream, indentation, type stack, current parameter state, and tag-generation context (`filename`, `abfd`, `syms`, `demangler`). `struct pr_stack` models nested type construction plus class/method/tag metadata. `pr_fns` and `tg_fns` are the two callback vtables. `print_debugging_info()` selects one and initializes output.
- Dependencies: Depends on the abstract debug API from `debug.h`/`budbg.h`, BFD symbol and line lookup, and optional demangling via `demangle.h`. Tag generation uses `bfd_find_nearest_line` through `translate_addresses()`.
- Integration role: This is the output side paired with readers like `rddbg.c`/`rdcoff.c`. The various `pr_*` functions mutate a stack of type strings while the debug writer walks types, functions, variables, classes, and blocks. The `tg_*` variants reinterpret the same events into extended ctags-like records.
- Risks: Stack discipline is critical; many callbacks assume `info->stack` or `stack->next` is non-null and use `assert`, so malformed debug streams can become hard failures in debug builds. The type-string builder uses repeated heap concatenation and placeholder substitution with `|`, which is compact but delicate. There is duplicated forward declaration text for `tg_struct_field`, hinting at maintenance roughness though not semantic breakage.
- Study notes: Read `print_debugging_info()`, then the helper primitives `push_type`, `substitute_type`, `pop_type`. After that, compare a few paired handlers like `pr_start_class_type` vs `tg_start_class_type` and `pr_variable` vs `tg_variable` to see how the same IR feeds two output formats.
