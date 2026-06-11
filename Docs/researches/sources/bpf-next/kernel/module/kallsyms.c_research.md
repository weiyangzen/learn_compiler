# Research: sources/bpf-next/kernel/module/kallsyms.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/kallsyms.c`
- Purpose: module symbol-table retention, compaction, and lookup support for kallsyms-style symbol resolution.
- Important symbols: export lookup helpers `lookup_exported_symbol()`/`is_exported()`, symbol typing `elf_type()`, filters `is_core_symbol()`, layout/build functions `layout_symtab()` and `add_kallsyms()`, runtime lookup APIs `module_address_lookup()`, `lookup_module_symbol_name()`, `module_get_kallsym()`, `module_kallsyms_lookup_name()`, `module_kallsyms_on_each_symbol()`.
- Behavior: keeps a full temporary symbol table in init memory plus a reduced core-only copy for post-init use; computes per-symbol type chars similar to `nm`.
- Dependencies/integration: fed by `main.c` after relocation; uses `struct mod_kallsyms`, build-id parsing, RCU-safe module iteration, and module memory ranges to derive symbol extents.
- Risks/study notes: symbol lookup is linear within a module for nearest-symbol resolution; correctness depends on timely switch from init kallsyms to `core_kallsyms` in `do_init_module()`.
