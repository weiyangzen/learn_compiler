# Research: sources/binutils-gdb/opcodes/lm32-asm.c

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/lm32-asm.c`
- Purpose: CGEN-generated LM32 assembler front end. It parses textual operands/instructions into `CGEN_FIELDS`, selects a matching `CGEN_INSN`, and delegates final encoding to insert handlers.
- Important symbols/config: `parse_imm`, `parse_hi16`, `parse_lo16`, `parse_gp16`, `parse_got16`, `parse_gotoff_hi16`, `parse_gotoff_lo16` implement LM32-specific immediate/relocation syntax. `lm32_cgen_parse_operand` is the operand switchboard. `lm32_cgen_build_insn_regex` builds mnemonic/syntax regexes for fast prefiltering. `lm32_cgen_assemble_insn` is the main entry point.
- Dependencies: relies on CGEN parse helpers such as `cgen_parse_signed_integer`, `cgen_parse_address`, `cgen_parse_keyword`; BFD relocation constants like `BFD_RELOC_HI16`, `BFD_RELOC_GPREL16`, `BFD_RELOC_LM32_16_GOT`; opcode/insert tables initialized by `lm32_cgen_init_opcode_table` and `lm32_cgen_init_ibld_table`.
- Integration role: bridges assembly syntax to the LM32 opcode database from `lm32-opc.c` and bitfield insertion logic from `lm32-ibld.c`. Regex prechecks reduce full parse attempts over hashed candidate instructions.
- Risks/study notes: generated file, so durable fixes belong in the CGEN source. Parsing is mostly all-or-nothing with limited backtracking. `parse_imm` enforces 16-bit signed fit via manual masking rules; relocation wrappers accept special forms like `hi(...)`/`lo(...)`/`gp(...)` and return generic “missing `)`” or expectation errors, which are good checkpoints when tracing assembler failures.
