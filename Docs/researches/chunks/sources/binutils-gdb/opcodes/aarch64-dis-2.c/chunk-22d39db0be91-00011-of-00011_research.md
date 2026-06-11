## `sources/binutils-gdb/opcodes/aarch64-dis-2.c`

This chunk is the tail of the AArch64 opcode decoder and operand extractor. It finishes a large bit-test decision tree inside `aarch64_opcode_lookup_1(word)`, then defines the public lookup/iteration helpers that turn a 32-bit instruction word into entries from `aarch64_opcode_table`, plus the dispatcher that extracts operands by `enum aarch64_opnd`.

Important symbols visible here:
- `aarch64_opcode_lookup(uint32_t word)`: wraps `aarch64_opcode_lookup_1` and returns `aarch64_opcode_table + index`. The preceding comment says alias opcodes are ignored at this stage.
- `aarch64_find_next_opcode(const aarch64_opcode *opcode)`: maps one opcode-table entry to another entry with the same encoding family. Visible chains cover many overlapping encodings, especially FP/BF16, SVE/SME, system instructions, SIMD immediates, and scalar/vector narrowing/convert variants.
- `aarch64_find_alias_opcode(const aarch64_opcode *opcode)`: maps canonical opcodes to preferred aliases such as `sbc -> ngc`, `subs -> cmp`, `madd -> mul`, `orr -> mov`, SVE `cpy/dup/sel` to `mov`, and many system-instruction aliases.
- `aarch64_find_next_alias_opcode(const aarch64_opcode *opcode)`: iterates through alias families in the opposite direction / full alias chain.
- `aarch64_extract_operand(...)`: a very large dispatch table from operand enum to extractor helper, grouping core GPR/FP/SIMD operands, modified immediates, system registers, barriers, SVE/SME register lists/tiles/addresses, RCPC3 addressing, and MOPS operands.

Dependencies visible in this slice:
- Tables/enums: `aarch64_opcode_table`, `aarch64_operands`, `enum aarch64_opcode_idx`, `enum aarch64_opnd`.
- Types: `aarch64_opcode`, `aarch64_operand`, `aarch64_opnd_info`, `aarch64_inst`, `aarch64_operand_error`, `aarch64_insn`.
- Many specialized extractors such as `aarch64_ext_regno`, `aarch64_ext_imm`, `aarch64_ext_addr_*`, `aarch64_ext_sysreg`, `aarch64_ext_sve_*`, `aarch64_ext_sme_*`, etc. Their implementations are not shown here, but this function is the central routing layer to them.

Integration role:
- This code is on the binary-tooling hot path for disassembly/decoding. The nested `word` bit checks choose an opcode ID for AdvSIMD/FP/SVE/SME/system encodings, including instructions like `fmla/fmls`, `movi/mvni/orr/bic` SIMD immediates, `fmadd/fmsub`, `sqdmull`, `sdot/udot/fdot/bfdot`, narrowing shifts, and FP immediate/convert forms.
- The `find_next_*` helpers appear to support trying alternate interpretations for shared encodings, while alias helpers support printing friendlier mnemonics after the canonical decode.
- `aarch64_extract_operand` is the handoff from opcode metadata to concrete operand decoding.

Risks and sharp edges visible here:
- The code relies on pointer subtraction (`opcode - aarch64_opcode_table`, `self - aarch64_operands`) matching enum ordering exactly. Any enum/table drift would silently misdecode.
- The switch tables are huge and repetitive; they look generated, and manual edits would be fragile.
- Some alias mappings visibly return the same opcode (`d503323f_dsb_BARRIER_DSB_NXS`, `d5031000_wfet_Rd`, `d5031020_wfit_Rd`), so callers must not assume alias lookup always changes the key.
- `aarch64_extract_operand` ends with `assert (0); abort ();`, so an unhandled operand kind is a hard failure rather than a recoverable decode error.

Study notes:
- The bit-pattern comments above each return are valuable: they show the exact encoding mask for each selected opcode and make the decision tree auditable.
- The visible instruction coverage is heavily modern AArch64: SVE, SME, BF16, atomics, MOPS/RCPC3-style operands, and system hint/barrier aliases.
- For understanding behavior, read this file as three layers: `word -> opcode index`, `opcode -> alternate/alias opcode`, and `operand kind -> extractor helper`.
