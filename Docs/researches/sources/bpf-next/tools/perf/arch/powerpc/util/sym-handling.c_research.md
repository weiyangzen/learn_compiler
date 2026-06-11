# Research: sources/bpf-next/tools/perf/arch/powerpc/util/sym-handling.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/util/sym-handling.c`
**Purpose:** PowerPC-specific symbol normalization and probe offset adjustment. **Key symbols/config:** `arch__choose_best_symbol()` rejects syscall alias names like `SyS*`/`compat_SyS*`; on non-ELFv2 builds, comparison/normalization helpers strip a leading dot; on ELFv2 builds, `arch__sym_update()` stores `st_other`, and `arch__fix_tev_from_maps()` / `arch__post_process_probe_trace_events()` adjust probe locations to local entry points using `PPC64_LOCAL_ENTRY_OFFSET`. **Dependencies/integration:** tied to symbol lookup, probe-event generation, and libelf-enabled symbol metadata. **Risks/study notes:** behavior is heavily ABI-dependent; the explicit `+8` KALLSYMS case is PowerPC-specific knowledge that matters for probe accuracy.
