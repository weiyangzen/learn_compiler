# Research: sources/bpf-next/include/linux/module.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/module.h`
- Primary kernel module header: declares module metadata macros, module lifecycle entrypoints, symbol lookup/refcount APIs, per-module memory layout, sysfs representation, kallsyms hooks, and the central `struct module`.
- Important symbols/config: `module_init()`, `module_exit()`, `MODULE_*` metadata macros, `MODULE_DEVICE_TABLE()`, `struct module`, `enum module_state`, `enum mod_mem_type`, `try_module_get()`/`module_put()`, `symbol_get()`/`symbol_put()`. Large parts are gated by `CONFIG_MODULES`, `CONFIG_SYSFS`, `CONFIG_KALLSYMS`, `CONFIG_MODULE_UNLOAD`, `CONFIG_LIVEPATCH`.
- Integration role: nearly every loadable driver includes this; module loader, sysfs, kallsyms, livepatch, BPF/raw events, tracing, KUnit, and architecture-specific module code all hang off `struct module`.
- Risks/study notes: this is both source API and deep internal ABI. Refcount/lifetime rules around `try_module_get()`, section layout classification, and config-dependent `struct module` members are critical; many helpers intentionally degrade to stubs when modules are disabled.
