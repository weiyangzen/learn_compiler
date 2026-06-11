# Research: sources/binutils-gdb/gas/config/tc-wasm32.c

Source group: `group-000205-9ba9d775ff0c`
Grouped report: `Docs/researches/groups/group-000205-9ba9d775ff0c_research.md`

## `sources/binutils-gdb/gas/config/tc-wasm32.c`

- Purpose: machine-dependent assembler implementation for wasm32, including opcode lookup, operand parsing, LEB128/immediate encoding, relocation generation, and minimal backend option handling.
- Important symbols/config:
  - `enum wasm_class` groups instructions by operand behavior instead of per-opcode parsing logic.
  - `wasm32_opcodes[]` is populated from `opcode/wasm.h` through `WASM_OPCODE(...)`; the table drives mnemonic lookup and class dispatch.
  - Global syntax settings: comments `";#"`, no line separator chars, no machine pseudo-ops beyond the empty table.
- Core assembly flow:
  - `md_begin` builds `wasm32_hash` from opcode names and sets GAS flags: no link relaxation, section-name substitution enabled, comments allowed, locals kept.
  - `md_assemble` extracts mnemonic, finds the first matching opcode, emits DWARF line info, then delegates operand parsing to `wasm32_operands`.
  - `wasm32_operands` emits the opcode byte and encodes immediates according to class: block types, load/store alignment+offset, locals, branch depths, calls, constants, `br_table`, and synthetic `signature`.
- Encoding and relocations:
  - Integer immediates use `wasm32_put_{u,s}leb128`; symbolic expressions are turned into padded placeholder bytes plus relocations via `wasm32_leb128`.
  - Special relocation syntaxes are recognized inline: `@gotcode`, `@got`, `@plt{...}`. `@plt{sig}` also emits a second relocation `R_WASM32_PLT_SIG` against a synthetic signature symbol.
  - `md_apply_fix` only fully resolves non-symbolic, non-PC-relative values in place; plain PC-relative `BFD_RELOC_32` is converted to `BFD_RELOC_32_PCREL`.
  - `tc_gen_reloc` turns `fixS` into ELF relocations using BFD lookup.
- Dependencies/integration role:
  - Uses GAS parser/expression machinery (`expression`, `input_line_pointer`, `float_cons`, `frag` append macros, `reloc_list`).
  - Depends on ELF wasm relocation names from `elf/wasm32.h` and opcode metadata from `opcode/wasm.h`.
  - Integrates with DWARF via `dwarf2_emit_insn`.
- Risks:
  - `str_hash_insert` stores one opcode per name; if `opcode/wasm.h` contains duplicate mnemonics whose encoding differs by signature/class, lookup relies on the “first inserted” entry and this file does not disambiguate further.
  - `wasm32_signature` assumes a narrow `F[ilfd]*v?E`-style syntax and reports errors late while already consuming input.
  - `wasm32_put_long_uleb128(bits, 0)` pads relocation placeholders to a fixed encoded width; backend/linker must agree with this non-minimal form.
  - `strndup`-allocated signature strings are passed to `symbol_find_or_make`; ownership expectations are not visible here.
- Study notes:
  - This backend is intentionally simple: no relaxation, almost all complexity is in operand-class parsing and relocation synthesis.
  - The synthetic `"signature"` pseudo-instruction is notable: it is modeled as an opcode class even though the comment says it is not an opcode.
