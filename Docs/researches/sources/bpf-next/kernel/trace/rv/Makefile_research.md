# Research: sources/bpf-next/kernel/trace/rv/Makefile

Source group: `group-003944-749dc40fd0b8`
Grouped report: `Docs/researches/groups/group-003944-749dc40fd0b8_research.md`

## `sources/bpf-next/kernel/trace/rv/Makefile`
- Purpose: build manifest for the runtime verification subsystem and its monitor/reactor modules.
- Important configuration mapping: `obj-$(CONFIG_RV) += rv.o` is the core; each `CONFIG_RV_MON_*` selects a corresponding monitor object under `monitors/...`; reactor objects are gated by `CONFIG_RV_REACTORS`, `CONFIG_RV_REACT_PRINTK`, and `CONFIG_RV_REACT_PANIC`.
- Build detail: `ccflags-y += -I $(src)` is explicitly needed for trace events.
- Integration role: central place where newly added monitors must be registered for compilation, matching the “Add new monitors here” comments in both Makefile and Kconfig.
- Study notes: this file confirms that many monitors are built as separate module/object groupings rather than one monolith.
