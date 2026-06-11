# Research: sources/bpf-next/kernel/module/internal.h

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/internal.h`
- Purpose: private umbrella header for the module loader subsystem, defining shared types, feature stubs, loader metadata, and cross-file APIs.
- Important symbols: `struct load_info`, `struct kernel_symbol`, `struct find_symbol_arg`, `struct module_use`, `struct mod_tree_root`, duplicate-load enum `fail_dup_mod_reason`, statistics and taint-tracking structs, many `CONFIG_*`-guarded declarations/stubs.
- ABI/config details: `SH_ENTSIZE_*` macros steal high bits of `sh_entsize` to encode `mod_mem_type`; `load_info` carries both parsed ELF state and decompression bookkeeping.
- Dependencies/integration: included by nearly every file in `kernel/module/`; centralizes optional feature hooks so `main.c` can call helpers without repeated `#ifdef` clutter.
- Risks/study notes: good map of subsystem boundaries. The `sh_entsize` overloading is subtle and fundamental to section layout flow.
