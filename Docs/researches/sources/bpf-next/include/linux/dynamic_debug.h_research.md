# Research: sources/bpf-next/include/linux/dynamic_debug.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dynamic_debug.h`
Core dynamic-debug metadata and macro machinery. Important pieces are `struct _ddebug`, class-map support (`struct ddebug_class_map`, `DECLARE_DYNDBG_CLASSMAP`), config-sensitive static-key branching, and the factory macros backing `dynamic_pr_debug()`, `dynamic_dev_dbg()`, `dynamic_hex_dump()`, and friends. Dependencies include jump labels, build-bug checks, printk/device/netdev helpers, and config gating; integration role is compile-time instrumentation plus runtime callsite selection via special ELF sections. Risks/study notes: behavior changes substantially with `CONFIG_DYNAMIC_DEBUG`, `CONFIG_DYNAMIC_DEBUG_CORE`, `CONFIG_JUMP_LABEL`, and `DEBUG`; metadata layout/class-id bit width is ABI-like for the control plane; and macros intentionally duplicate format strings and rely on linker section collection.
