# Research: sources/bpf-next/include/linux/module_symbol.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/module_symbol.h`
- Small helper header for module symbol processing.
- Important symbols: `enum ksym_flags` currently only exposes `KSYM_FLAG_GPL_ONLY`; `is_mapping_symbol()` filters ELF mapping/local symbols such as `.L*`, `L0*`, and `$*`.
- Integration role: module/kallsyms code can ignore non-real symbols when walking/exporting symbol tables.
- Risks/study notes: symbol-name heuristics are architecture/toolchain sensitive; changing this can affect exported symbol visibility or alias processing.
