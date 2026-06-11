# Research: sources/bpf-next/tools/perf/arch/mips/include/dwarf-regs-table.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/mips/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for MIPS. **Key symbols/config:** `mips_regstr_tbl[]` maps `$0..$31` plus `hi` and `lo` at DWARF slots 64 and 65 via `REG_DWARFNUM_NAME`. **Dependencies/integration:** included by generic DWARF naming code. **Risks/study notes:** register 29 is spelled `"%29"` instead of `"$29"` in the visible table, which looks like a likely typo.
