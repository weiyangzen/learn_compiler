# Research: sources/bpf-next/tools/perf/arch/loongarch/util/unwind-libunwind.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/loongarch/util/unwind-libunwind.c`
**Purpose:** Maps libunwind LoongArch register IDs to perf’s internal register IDs. **Key symbols/config:** `libunwind__arch_reg_id()` handles `UNW_LOONGARCH64_R1..R31` and `UNW_LOONGARCH64_PC`, logging invalid IDs via `pr_err`. **Dependencies/integration:** connects libunwind stack unwinding to perf sample register storage. **Risks/study notes:** `R0` is intentionally absent from the mapping in this view; the trailing `return -EINVAL` is unreachable after the switch default.
