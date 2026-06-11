# Research: sources/bpf-next/tools/perf/arch/x86/include/dwarf-regs-table.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name tables for x86 32-bit and 64-bit. **Key symbols/config:** `x86_32_regstr_tbl[]` names eight GPRs, with `$stack` instead of `%sp`; `x86_64_regstr_tbl[]` names `%ax/%dx/.../%r15`. **Dependencies/integration:** included by generic DWARF register-name code. **Risks/study notes:** deliberately presentation-oriented names, not exact raw architectural register spellings.
