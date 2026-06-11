# Research: sources/bpf-next/tools/perf/arch/powerpc/include/dwarf-regs-table.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for PowerPC. **Key symbols/config:** `powerpc_regstr_tbl[]` maps `%gpr0..%gpr31` and selected special registers (`msr`, `ctr`, `link`, `xer`, `dar`, `dsisr`) at specific DWARF numbers. **Dependencies/integration:** consumed by generic DWARF register printing. **Risks/study notes:** references ABI specs in comments; only a subset of special registers is named.
