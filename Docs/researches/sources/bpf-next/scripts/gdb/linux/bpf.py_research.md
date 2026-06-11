# Research: sources/bpf-next/scripts/gdb/linux/bpf.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/bpf.py`
GDB-side BPF inspection helpers: enumerates BPF kallsyms and programs, monitors add/remove events with internal breakpoints, resolves BTF line info, and can synthesize temporary ELF objects for JITed programs so GDB can load symbols. Important symbols are `list_ksyms()`, `list_progs()`, `KsymMonitor`, `ProgMonitor`, `LInfoIter`, and `generate_debug_obj()`. Dependencies are strong: it needs `constants`, `lists`, `radixtree`, `utils`, kernel BPF internals, and an external `as` assembler. Main risks are runtime-environment dependence (`as` may be missing), exact breakpoint symbol names, and fragile assumptions about BTF/JIT metadata layout.
