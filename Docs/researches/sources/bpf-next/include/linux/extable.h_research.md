# Research: sources/bpf-next/include/linux/extable.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/extable.h`
Exception-table lookup/sort API. It declares generic and kernel-specific search helpers, extable sorting/trimming, plus module and BPF-JIT exception-table lookups guarded by `CONFIG_MODULES` and `CONFIG_BPF_JIT`. Integration is fault fixup during exception handling, boot-time extable preparation, and per-module/BPF JIT recovery. Dependencies are `struct exception_table_entry` and module infrastructure. Risk is control-flow criticality: bad extable data means faults stop being recoverable.
