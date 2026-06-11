# Research: sources/binutils-gdb/gas/config/tc-bfin.h

Source group: `group-000177-d77c74ba8dea`
Grouped report: `Docs/researches/groups/group-000177-d77c74ba8dea_research.md`

## `sources/binutils-gdb/gas/config/tc-bfin.h`
- Purpose: Blackfin target header defining GAS integration points and syntax behavior.
- Important symbols/configuration: ELF target format `elf32-bfin`; `TC_EOL_IN_INSN` allows multiline multi-issue instructions; `TC_EQUAL_IN_INSN` treats most `=` uses as instruction syntax, not assignment; label recognition is filtered through `bfin_start_label`; `TC_FORCE_RELOCATION` always preserves `BFD_RELOC_BFIN_16_LOW/HIGH`; anomaly-check flag `AC_05000074` is exposed via `ENABLE_AC_05000074`.
- Dependencies: exports hooks implemented in `tc-bfin.c` such as `bfin_eol_in_insn`, `bfin_fix_adjustable`, `bfin_force_relocation`, and relies on generic GAS macros for syntax lexing and PC-relative fixups.
- Integration role: this header mainly shapes frontend parsing rules for Blackfin’s unusual syntax and controls relocation-adjustment policy.
- Risks: `TC_EQUAL_IN_INSN` being broad is necessary because Blackfin instructions often contain `=`, but it also increases ambiguity pressure on the parser; forcing low/high relocations to survive changes how much GAS can resolve locally.
- Study notes: this header is small but important for understanding why Blackfin syntax handling differs from conventional GAS backends.
