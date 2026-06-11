# Research: sources/binutils-gdb/gas/config/tc-avr.c

Source group: `group-000177-d77c74ba8dea`
Grouped report: `Docs/researches/groups/group-000177-d77c74ba8dea_research.md`

## `sources/binutils-gdb/gas/config/tc-avr.c`
- Purpose: full AVR assembler backend implementation for GAS. It handles opcode lookup, MCU selection, operand parsing, relocation/fixup generation, linker-relaxation cooperation, AVR property-section emission, DWARF CFI setup, and the `__gcc_isr` pseudo-instruction expansion.
- Important symbols/configuration: `avr_opcodes[]` is populated from `opcode/avr.h`; `mcu_types[]` maps MCU names to ISA/machine IDs; `avr_opt` stores command-line feature switches; `exp_mod[]` and `exp_mod_data[]` define AVR-specific relocation modifiers like `lo8`, `hi8`, `hh8`, `pm_*`, `gs`; `avr_isr` tracks state for `__gcc_isr`; `avr_frag_data` fields are populated for alignment/org property recording.
- Dependencies: uses GAS core parsing/emission APIs (`expression`, `fix_new_exp`, `frag_more`, `frag_new`, `frag_wane`, `subseg_set`), BFD machine/reloc enums from `elf/avr.h` and `elf32-avr.h`, and dwarf helpers from `dwarf2dbg.h`/`dw2gencfi.h`.
- Integration role: `md_begin`, `md_parse_option`, `md_assemble`, `md_apply_fix`, `tc_gen_reloc`, `avr_pre_output_hook`, and `avr_post_relax_hook` connect AVR logic into the normal GAS pipeline. Relaxation-aware paths preserve relocations for the linker, and the backend additionally synthesizes `.avr.prop` metadata for `.org`/`.align`.
- Risks: operand parsing is table-driven and constraint-character based, so opcode table correctness is critical; relaxation changes semantics of symbol subtraction, relocation forcing, and fix adjustability; `__gcc_isr` depends on strict chunk ordering and current-frag-chain patch-up; property-section generation depends on fragment metadata being captured before late hooks run.
- Study notes: read `avr_operand` and `avr_operands` first to understand how constraints map to fixups and opcode bits; then study `md_apply_fix` for exact relocation encoding rules; finally inspect `avr_update_gccisr`/`avr_patch_gccisr_frag` and the `.avr.prop` creation path for the backend’s two nonstandard subsystems.
