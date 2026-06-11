# Research: sources/binutils-gdb/opcodes/m32c-asm.c

Source group: `group-000557-cdcf26ee0051`
Grouped report: `Docs/researches/groups/group-000557-cdcf26ee0051_research.md`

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
