# Research: sources/bpf-next/tools/perf/arch/mips/util/unwind-libunwind.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/mips/util/unwind-libunwind.c`
**Purpose:** Translates libunwind MIPS register IDs into perf register IDs. **Key symbols/config:** `libunwind__arch_reg_id()` maps contiguous ranges `UNW_MIPS_R1..R25`, `R28..R31`, plus `UNW_MIPS_PC`; errors go to `pr_err`. **Dependencies/integration:** feeds perf’s unwind path. **Risks/study notes:** registers 26 and 27 are intentionally skipped in the mapping here; callers must tolerate `-EINVAL` for unsupported libunwind IDs.
