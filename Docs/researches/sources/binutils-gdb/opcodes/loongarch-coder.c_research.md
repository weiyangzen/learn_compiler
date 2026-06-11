# Research: sources/binutils-gdb/opcodes/loongarch-coder.c

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/loongarch-coder.c`
- Purpose: hand-written LoongArch opcode utility layer for parsing operand format strings, encoding/decoding split immediates, splitting argument lists, and expanding macro templates.
- Important symbols/config: `loongarch_decode_imm` and `loongarch_encode_imm` translate between bit-field specs like `10:10<<2` and integer immediates. `loongarch_parse_format` validates and tokenizes operand format strings into escape codes and bitfield slices. `loongarch_foreach_args` walks arguments and invokes a caller-supplied helper to accumulate an instruction word.
- Dependencies: depends on `opcode/loongarch.h` for `insn_t`, `MAX_ARG_NUM_PLUS_2`, and LoongArch opcode metadata. Uses standard library parsing helpers (`strtol`, `atoi`) and heap allocation for string helpers.
- Integration role: shared infrastructure under LoongArch assembler/disassembler/macro-expansion code. It separates format-string interpretation from architecture policy by using callback hooks (`helper`, `map`, macro helper).
- Risks/study notes: format parsing is strict and returns `-1` on malformed patterns; callers need to propagate that cleanly. `loongarch_expand_macro_with_format_map` allocates a fixed `1024 + 6 * len_str` buffer based on comments/assumptions rather than exact sizing, so this is a notable place to inspect if macro expansion rules evolve. Signed-width handling in `loongarch_bits_imm_needed` is subtle and worth testing around negative edge cases.
