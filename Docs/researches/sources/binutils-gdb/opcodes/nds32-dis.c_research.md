# Research: sources/binutils-gdb/opcodes/nds32-dis.c

Source group: `group-000570-ead9a862526c`
Grouped report: `Docs/researches/groups/group-000570-ead9a862526c_research.md`

## `sources/binutils-gdb/opcodes/nds32-dis.c`
- Purpose: NDS32 disassembler backend. It decodes bytes from `disassemble_info`, distinguishes code from mapped data, resolves opcode variants, and prints canonical assembly text.
- Important symbols: `print_insn_nds32()` is the top-level entry; `disassemble_init_nds32()` builds the opcode hash table once. `nds32_mask_opcode()` computes a normalized lookup key from raw instruction bits. `nds32_special_opcode()` and `nds32_filter_unknown_insn()` refine/validate matches for aliases, reserved-zero fields, FPU-vs-COP overlap, `nop`, `cctl` subtypes, and similar cases.
- Dependencies/integration: shares `nds32_opcodes`, `nds32_operand_fields`, and keyword tables from the assembler side through `nds32-asm.h`. Uses BFD/disassembler APIs for memory reads, symbol tables, endianness helpers, and formatted address printing.
- Printing model: unlike the assembler, it reparses `opc->instruction` on the fly in `nds32_parse_opcode()`, using `match_field()` plus field metadata to reconstruct operands. `nds32_parse_audio_ext()` reverses several split-field encodings used by audio-extension instructions.
- Data/code integration role: mapping symbols `$c`, `$d0`..`$d4` drive whether bytes are treated as instructions or emitted as `.byte`/`.short`/`.word`/`.dword`/`.qword`. `nds32_private_data` caches mapping-symbol state between calls.
- Risks: opcode hashing is numeric and simple (`value % 49`), so correctness depends on collision chaining via `next`. One-time static initialization and reused global `opcode_htab` are not thread-safe. The mapping-symbol sentinel logic is subtle and worth rechecking if symbol-driven decoding behaves oddly. Disassembly also assumes the template strings remain aligned with field definitions.
- Study notes: for decode flow, follow `print_insn_nds32()` -> `print_insn16()`/`print_insn32()` -> `nds32_mask_opcode()` -> `nds32_special_opcode()` -> `nds32_parse_opcode()`.
