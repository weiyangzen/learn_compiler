# Research: sources/bpf-next/scripts/gdb/linux/symbols.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/symbols.py`
Primary symbol-management entrypoint for GDB sessions. It reloads `vmlinux`, scans module object files, loads section-aware module symbols, handles s390 KASLR/vmcore special cases, and optionally tracks BPF JIT symbols using the BPF helper module. Important symbols are `LxSymbols`, `LoadModuleBreakpoint`, `_update_module_files()`, `_section_arguments()`, `load_all_symbols()`, and the BPF add/remove monitor hooks. Risks are broad integration risks: filename matching is heuristic, symbol reload drops and re-adds all symbols, and BPF symbol support relies on temp objects surviving for `remove-symbol-file`.
