# Research: sources/bpf-next/tools/perf/arch/loongarch/include/dwarf-regs-table.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/loongarch/include/dwarf-regs-table.h`
**Purpose:** DWARF register-number to display-name table for LoongArch. **Key symbols/config:** `loongarch_regstr_tbl[]` exists only under `DEFINE_DWARF_REGSTR_TABLE`; maps 32 GPRs to `%r0`..`%r31`. **Dependencies/integration:** included by generic DWARF register-name code. **Risks/study notes:** only GPRs are listed; special registers are absent in this view.
