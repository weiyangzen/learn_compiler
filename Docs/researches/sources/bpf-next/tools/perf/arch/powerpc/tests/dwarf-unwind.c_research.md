# Research: sources/bpf-next/tools/perf/arch/powerpc/tests/dwarf-unwind.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/tests/dwarf-unwind.c`
**Purpose:** Builds a synthetic user-register and user-stack sample for PowerPC DWARF unwind tests. **Key symbols/config:** `sample_ustack()` copies up to 8 KiB from the stack pointer in `PERF_REG_POWERPC_R1`; `test__arch_unwind_sample()` allocates `PERF_REGS_MAX`, calls `perf_regs_load()`, and fills `regs_dump`. **Dependencies/integration:** depends on thread/maps APIs, `perf_regs_load`, and test harness types. **Risks/study notes:** unlike the x86 variant, this code does not `map__put(map)` after `maps__find()`, which may indicate a refcount leak depending on API semantics.
