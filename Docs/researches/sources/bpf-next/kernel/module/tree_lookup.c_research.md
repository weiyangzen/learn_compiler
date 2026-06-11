# Research: sources/bpf-next/kernel/module/tree_lookup.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/tree_lookup.c`
- Purpose: fast address-to-module lookup using an RCU-friendly latched RB tree.
- Important symbols: comparator helpers `__mod_tree_val()`, `__mod_tree_size()`, `mod_tree_less()`, `mod_tree_comp()`, mutators `mod_tree_insert()`, `mod_tree_remove_init()`, `mod_tree_remove()`, lookup `mod_find()`.
- Configuration: compiled only when `CONFIG_MODULES_TREE_LOOKUP` is enabled, which Kconfig ties to heavy lookup users like perf/tracing/CFI.
- Dependencies/integration: `main.c` maintains coarse bounds in `mod_tree` and delegates exact lookups here from `__module_address()`.
- Risks/study notes: inserts every populated `module_memory` segment, not just text, so callers must still filter by memory type when they need text-only matches.
