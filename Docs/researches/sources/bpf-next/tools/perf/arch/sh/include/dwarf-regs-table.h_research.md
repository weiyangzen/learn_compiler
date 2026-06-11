# Research: sources/bpf-next/tools/perf/arch/sh/include/dwarf-regs-table.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/sh/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for SuperH. **Key symbols/config:** `sh_regstr_tbl[]` names `r0..r15`, `pc`, and `pr`. **Dependencies/integration:** included by generic DWARF naming code. **Risks/study notes:** compact table; no extra special registers beyond `pc/pr` in this view.
