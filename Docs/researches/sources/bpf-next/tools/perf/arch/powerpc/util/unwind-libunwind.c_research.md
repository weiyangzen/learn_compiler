# Research: sources/bpf-next/tools/perf/arch/powerpc/util/unwind-libunwind.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/util/unwind-libunwind.c`
**Purpose:** Maps libunwind PPC64 register IDs to perf register IDs. **Key symbols/config:** `libunwind__arch_reg_id()` handles GPR0-31 plus `LR`, `CTR`, `XER`, and `NIP`; invalid values log with `pr_err`. **Dependencies/integration:** bridge between libunwind and perf sample register numbering. **Risks/study notes:** this file is PPC64-specific in the visible mapping; trailing fallback `return -EINVAL` is redundant.
