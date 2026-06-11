# Research: sources/bpf-next/tools/perf/arch/powerpc/util/skip-callchain-idx.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/util/skip-callchain-idx.c`
**Purpose:** Post-processes PowerPC callchains to discard kernel-saved LR entries that are not semantically needed. **Key symbols/config:** `check_return_reg()` and `check_return_addr()` use libdwfl DWARF CFI (`.eh_frame` then `.debug_frame`) to decide whether the return address is on stack, still in LR, or LR plus a not-yet-used new frame; `arch_skip_callchain_idx()` returns slot `2`, `3`, or `-1`. **Dependencies/integration:** depends on thread/symbol/map resolution plus elfutils `Dwfl`/`Dwarf_Frame`; fixes duplicate arcs in call graphs. **Risks/study notes:** accuracy depends on available and correct unwind info; debug logging dereferences `al.sym->name` after symbol lookup and assumes a symbol was found when a DSO was found.
