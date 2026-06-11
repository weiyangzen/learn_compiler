# Research: sources/bpf-next/scripts/mod/file2alias.c

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/mod/file2alias.c`
Core modalias generator for `modpost`: it reads serialized device ID tables from ELF objects and emits deduplicated `MODULE_ALIAS` strings into `mod->aliases`. Key pieces are `module_alias_printf`, the `DEF_FIELD`/`DEF_FIELD_ADDR` offset readers, the large family of `do_*_entry()` formatters, the `devtable[]` dispatch table, and `handle_moddevtable()`; it depends on `devicetable-offsets.h`, `modpost.h`, linked-list helpers, and kernel `mod_devicetable` definitions, with main risks around strict size/terminator validation, host/target layout correctness, and the large surface area for per-bus alias format regressions.
