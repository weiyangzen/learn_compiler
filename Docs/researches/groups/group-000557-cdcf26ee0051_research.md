## `sources/binutils-gdb/opcodes/m10300-opc.c`
Purpose: static opcode/operand description tables for Matsushita MN10300-family assemblers/disassemblers in `libopcodes`. The file is entirely data-driven: it defines operand encodings first, then a very large ordered instruction table.

Important symbols/configuration:
- `mn10300_operands[]`: indexed operand descriptors `(bits, shift, flags)` for register classes, immediates, PC-relative displacements, memory addresses, register lists, special registers (`PSW`, `MDR`, `USP`, `FPCR`, etc.), AM33 extended registers, and FP register encodings.
- Operand index macros (`DN0`, `IMM16_PCREL`, `SD8N_PCREL`, `FSM0`, `FDN1`, etc.) are local numeric IDs into `mn10300_operands[]`.
- Helper operand-sequence macros:
  - `MEM(ADDR)`, `MEMINC(ADDR)`, `MEMINC2(ADDR,INC)`, `MEM2(ADDR1,ADDR2)` expand to parenthesized addressing forms used in opcode rows.
- `mn10300_opcodes[]`: ordered instruction patterns with mnemonic, opcode value, mask, match mask, format (`FMT_*`), processor gate (`AM30`, `AM33`, `AM33_2`, or `0`), and operand list.
- `mn10300_num_opcodes`: exported table size.

Dependencies/integration role:
- Depends on `opcode/mn10300.h` for `struct mn10300_operand`, `struct mn10300_opcode`, operand flag bits (`MN10300_OPERAND_*`), format IDs, and processor constants.
- Consumed by GNU assembler/disassembler logic for encode/decode and instruction selection. Comments explicitly say the disassembler takes the first matching row, so table order is semantic, not cosmetic.

Notable behaviors:
- Immediate/displacement descriptors encode promotion/relaxation policy (`PROMOTE`, `RELAX`, `PCREL`, `SIGNED`, `SPLIT`, `24BIT`, `MEMADDR`, `EXTENDED`, `REG_LIST`).
- Several 32-bit forms are split across main and extension words, with overloaded `bits`/`shift` fields documenting nontrivial layouts (`IMM32_HIGH24_LOWSHIFT16`, `IMM32_HIGH8`, FP register negative shifts).
- The opcode table covers core integer ops, memory moves, AM33 DSP-ish packed ops, floating-point ops, simulator extensions (`syscall`, `break`), synthetic aliases, and many `udf*` encodings.
- Comments document ordering hazards, e.g. longer/specialized `mov` variants before general ones, symbolic-immediate ambiguity, and “favor shorter move instructions” rules.

Risks:
- Extremely order-sensitive first-match table; inserting a new row in the wrong place can silently change assembly/disassembly.
- Manual encoding is brittle: many near-duplicate rows differ only in mask bits, processor gate, or operand promotion behavior.
- Several in-source `FIXME` notes show spec uncertainty for FP instructions/register constraints.
- Negative/shifted operand encodings for FP and accumulator fields are non-obvious and easy to misread.

Study notes:
- Read this file as a declarative ISA database, not executable logic.
- Start with operand flags in `mn10300.h`; many table rows only make sense once `PROMOTE`/`RELAX`/`SPLIT` semantics are clear.
- For any mnemonic family (`mov`, `movbu`, `fmov`, packed AM33 ops), trace rows top-to-bottom to understand precedence and architecture-specific fallbacks.
- The terminating `{ 0, ... }` opcode entry is a sentinel for consumers that iterate until null.

## `sources/binutils-gdb/opcodes/m32c-asm.c`
Purpose: machine-generated CGEN assembler front-end for M32C, with target-specific operand parsers inserted into the generated skeleton. It turns input text into `CGEN_FIELDS`, applies reloc-aware parsing rules, and then delegates bit insertion to CGEN-generated insert handlers.

Important symbols/configuration:
- Generated/public entry points:
  - `m32c_cgen_parse_operand(...)`: giant operand switch mapping `M32C_OPERAND_*` IDs to parsers and destination `fields->...` slots.
  - `m32c_cgen_init_asm(...)`: initializes opcode/ibld tables and parse hooks.
  - `m32c_cgen_build_insn_regex(...)`: compiles per-insn regex prefilters from syntax strings.
  - `m32c_cgen_assemble_insn(...)`: main assembly loop over hashed candidate instructions.
- Core parser:
  - `parse_insn_normal(...)`: matches mnemonic/syntax characters and invokes `cd->parse_operand`.
- Target-specific helper parsers:
  - width/range parsers: `parse_unsigned6/8/16/20/24`, `parse_signed4/4n/8/16/24/32`
  - relocation-aware forms: `%dsp8(...)`, `%dsp16(...)`, `%hi8(...)`, `%lo16(...)`, `%hi16(...)`
  - bit/base compound parsers: `parse_unsigned_bitbase*`, `parse_signed_bitbase*`
  - suffix and register-set helpers: `parse_S/G/Q/Z/X`, `parse_regset`, `parse_r0l_r0h`, `parse_size`
  - `m32c_cgen_insn_supported(...)`: machine/ISA gating.

Dependencies/integration role:
- Depends on CGEN/BFD infrastructure: `m32c-desc.h`, `m32c-opc.h`, `CGEN_*` APIs, `bfd` relocation constants, `xregex`, `libiberty`, `safe-ctype`.
- Uses CGEN keyword tables such as `m32c_cgen_opval_h_*` to parse register/condition/control-register names.
- Fits between assembler text input and generated insert functions: parse step fills `CGEN_FIELDS`, insert step encodes bytes/queues relocs.

Notable behaviors:
- Several parsers deliberately reject literals beginning with `[` or recognizable register names so the assembler prefers addressing/register syntaxes over immediate parsing.
- Zero-valued immediates are treated specially to avoid prematurely selecting narrower displacement forms when a symbol/relocation may be intended.
- `%dsp8/%dsp16` require symbolic addresses; `%hi8/%hi16/%lo16` accept relocatable expressions and fold numeric constants directly.
- Bit-base operands are encoded as `bit + base*8`, with range and symbol-allowance policy varying by operand width.
- `parse_regset` encodes push/pop register masks differently (`PUSH` reverses bit order).
- Regex building is case-insensitive in a locale-stable way by expanding alphabetics to `[aA]`-style classes instead of using regex case-folding.

Risks:
- File header says “DO NOT EDIT”; local edits are regeneration hazards unless made in the CGEN source template.
- Operand parsing is full of target-specific edge cases; changing one helper can alter instruction form selection across many operands.
- `parse_insn_normal` assumes mnemonic-first syntax and leans on GAS whitespace normalization; non-GAS callers may hit rough edges.
- Error selection in `m32c_cgen_assemble_insn` is best-effort: candidate iteration can hide the most relevant parse failure behind a generic “bad instruction”.
- Regex prefiltering is only lexical; real selection still depends on operand parsers and insert handlers.

Study notes:
- To understand any operand, follow its `M32C_OPERAND_*` case in `m32c_cgen_parse_operand` to the helper and target `fields` slot.
- The most consequential custom logic is not the big switch but the narrow parsers that decide when a small encoding is legal versus when a relocatable/larger form must be used.
- `m32c_cgen_assemble_insn` is the control-flow hub: lookup candidates, regex filter, parse, insert, return first successful encoding.
