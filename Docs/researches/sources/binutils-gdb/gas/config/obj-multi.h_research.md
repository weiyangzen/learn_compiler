# Research: sources/binutils-gdb/gas/config/obj-multi.h

Source group: `group-000174-e2006f0ecffe`
Grouped report: `Docs/researches/groups/group-000174-e2006f0ecffe_research.md`

## `sources/binutils-gdb/gas/config/obj-multi.h`
Implements the indirection layer for selectable object-format emulation when `OBJ_HEADER` is not fixed at compile time. It maps generic GAS object hooks, symbol accessors, stab helpers, and section/symbol behaviors onto the current `this_format` / `this_emulation` dispatch tables, with optional inclusion of ELF/a.out support via `OBJ_MAYBE_ELF` and `OBJ_MAYBE_AOUT`. The key risk is macro opacity: nearly every object-format operation becomes an indirect call or accessor, so debugging requires tracking which emulation populated `this_format` and whether a hook is nullable or mandatory.
