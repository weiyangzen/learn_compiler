# Research: sources/binutils-gdb/gas/config/tc-avr.h

Source group: `group-000177-d77c74ba8dea`
Grouped report: `Docs/researches/groups/group-000177-d77c74ba8dea_research.md`

## `sources/binutils-gdb/gas/config/tc-avr.h`
- Purpose: AVR target header wiring GAS hooks/macros to the implementation in `tc-avr.c`.
- Important symbols/configuration: fixed ELF target format `elf32-avr`; `DIFF_EXPR_OK`; custom `.byte/.word` expression modifier support via `exp_mod_data_t`, `TC_PARSE_CONS_EXPRESSION`, and `TC_CONS_FIX_NEW`; relocation control through `TC_FORCE_RELOCATION`, `TC_VALIDATE_FIX`, `TC_VALIDATE_FIX_SUB`, `TC_LINKRELAX_FIXUP(SEG) 0`; AVR-specific DWARF defaults and CFI hook; fragment-side state via `struct avr_frag_data`.
- Dependencies: requires AVR relocation enums like `BFD_RELOC_AVR_*`, GAS fixup/frag hooks, and exported functions from `tc-avr.c` such as `avr_force_relocation`, `avr_allow_local_subtract`, `avr_handle_align`, `avr_fix_adjustable`.
- Integration role: this header determines which fixups are preserved for the linker, how local subtraction behaves under relaxation, when pre/post-output hooks run, and how AVR fragment metadata is initialized and consumed.
- Risks: `TC_VALIDATE_FIX` is a long whitelist of relocations intentionally skipped by GAS fixup resolution; if the set drifts from actual relaxation/linker requirements, output correctness changes. `TC_FX_SIZE_SLACK(2)` signals known fix-size mismatch tolerance, which is usually a fragile backend contract.
- Study notes: read this after `tc-avr.c` to see which functions are actually authoritative GAS hooks; the relaxation-related macros explain why some code in `md_apply_fix` leaves work to the linker.
