# Research: sources/bpf-next/tools/perf/arch/s390/include/dwarf-regs-table.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/s390/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for s390 plus a reusable alias. **Key symbols/config:** `s390_dwarf_regs[]` names GPRs, FP regs, control regs, access regs, and PSW pieces; under `DEFINE_DWARF_REGSTR_TABLE`, `s390_regstr_tbl` aliases that array. **Dependencies/integration:** used by generic DWARF naming code. **Risks/study notes:** unlike some other arch headers, the base array is always defined under the header guard, not only under the table macro.
