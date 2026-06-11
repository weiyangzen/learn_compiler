# Research: sources/bpf-next/tools/perf/arch/x86/tests/dwarf-unwind.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/dwarf-unwind.c`
**Purpose:** Builds a synthetic x86 user-register and user-stack sample for DWARF unwinding tests. **Key symbols/config:** `sample_ustack()` copies up to 8 KiB from `PERF_REG_X86_SP`, looks up the containing map, and unpoisons copied data under `MEMORY_SANITIZER`; `test__arch_unwind_sample()` allocates/fills `regs_dump` using `perf_regs_load()`. **Dependencies/integration:** depends on thread/maps APIs, `perf_regs_load`, and the test harness. **Risks/study notes:** unlike the PowerPC variant, this one explicitly `map__put(map)`, which suggests ownership discipline matters here.
