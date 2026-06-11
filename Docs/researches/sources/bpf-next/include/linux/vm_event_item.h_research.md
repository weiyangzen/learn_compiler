# Research: sources/bpf-next/include/linux/vm_event_item.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vm_event_item.h`
Enumerates VM event counters consumed by vmstat and memory-management accounting, with conditional expansion across zones and kernel features. The important mechanism is the macro-generated `FOR_ALL_ZONES(xx)` plus many `#ifdef CONFIG_*` gated items, ending in `NR_VM_EVENT_ITEMS`; non-THP builds deliberately make some THP constants compile-time traps via `BUILD_BUG()`. Integration is with per-CPU/event accounting code, and the main risk is enum layout drift across configs, which means any code indexing or exporting these counters must match the exact build configuration.
