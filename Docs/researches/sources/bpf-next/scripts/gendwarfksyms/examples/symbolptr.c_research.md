# Research: sources/bpf-next/scripts/gendwarfksyms/examples/symbolptr.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/examples/symbolptr.c`
- Purpose: example showing how `__gendwarfksyms_ptr_*` symbols preserve type information when the real exported symbol lacks DWARF, especially under Clang.
- Important symbols: `__GENDWARFKSYMS_EXPORT(sym)` emits a typed pointer in `.discard.gendwarfksyms`. It is used for `f`, `g`, and `p`.
- Dependencies/integration: matched by `symbols.c:is_symbol_ptr()` and consumed by `dwarf.c:save_symbol_ptr()`. This is the fallback path for externally defined functions/variables.
- Risks/study notes: correctness depends on `typeof(sym)` exactly matching the exported symbol’s signature. A mismatched helper symbol would silently feed wrong type information into versioning.
