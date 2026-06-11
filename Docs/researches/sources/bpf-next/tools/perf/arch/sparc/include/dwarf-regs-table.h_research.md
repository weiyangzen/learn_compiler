# Research: sources/bpf-next/tools/perf/arch/sparc/include/dwarf-regs-table.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/sparc/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for SPARC. **Key symbols/config:** `sparc_regstr_tbl[]` names global/output/local/input registers and a full `%f0..%f63` FP set. **Dependencies/integration:** used by generic DWARF register-name code. **Risks/study notes:** this table is broader than many others because it includes a large FP register bank.
