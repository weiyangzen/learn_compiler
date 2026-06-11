# Research: sources/bpf-next/tools/perf/arch/riscv/include/dwarf-regs-table.h

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/riscv/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for RISC-V. **Key symbols/config:** `riscv_regstr_tbl[]` maps DWARF slots 0-31 to architectural names via `REG_DWARFNUM_NAME`. **Dependencies/integration:** included by generic DWARF naming code. **Risks/study notes:** the macro prepends `%` and the invocations already pass names like `"%zero"`, so the resulting strings look like `%%zero`, `%%ra`, etc.; that visible construction is worth verifying.
