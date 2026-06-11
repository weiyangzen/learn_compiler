# Research: sources/binutils-gdb/opcodes/v850-dis.c

Source group: `group-000581-b5c0aa5fded0`
Grouped report: `Docs/researches/groups/group-000581-b5c0aa5fded0_research.md`

## `sources/binutils-gdb/opcodes/v850-dis.c`

Purpose: V850 disassembler implementation. It reads target memory through `disassemble_info`, determines instruction length/variant, extracts operands, validates opcode candidates from `v850_opcodes`, and prints assembly syntax.

Important symbols/configuration:
- `v850_cacheop_codes` / `v850_prefop_codes`: encoded-value lookup tables used when printing cache/prefetch operand mnemonics.
- `print_value()`: formatting policy for immediates, displacements, and PC-relative addresses.
- `get_operand_value()`: core extractor. Handles inline bitfields and extension words for `V850E_IMMEDIATE16`, `V850E_IMMEDIATE16HI`, `V850E_IMMEDIATE23`, and `V850E_IMMEDIATE32`; also performs sign extension when operand flags request it.
- Name helpers: `get_v850_sreg_name`, `get_v850_reg_name`, `get_v850_vreg_name`, `get_v850_cc_name`, `get_v850_float_cc_name`, `get_v850_cacheop_name`, `get_v850_prefop_name`.
- `disassemble()`: opcode matcher/printer. It filters `v850_opcodes` by mask/opcode, processor compatibility, and alias suppression; then revalidates operands using operand flags like `V850_NOT_R0`, `V850_NOT_SA`, `V850_NOT_IMM0`.
- `print_insn_v850()`: public entry point. It reads the first 2 bytes, infers 2/4/6/8-byte instruction forms with processor-specific heuristics, fetches the full encoding, calls `disassemble()`, and falls back to `.short`/`.long` if no opcode matches.

Dependencies/integration role:
- Depends on `opcode/v850.h` for opcode/operand tables and flags, `disassemble.h` for `disassemble_info`, `bfd_getl16`/`bfd_getl32` for little-endian decoding, and callback hooks in `disassemble_info` for memory reads and output.
- `info->mach` selects the active processor subset (`PROCESSOR_V850`, `V850E`, `V850E2`, `V850E2V3`, `V850E3V5`), so this file is the architecture-specific formatting/extraction layer on top of shared opcode metadata.
- The code carefully separates decoding from printing: operand extraction happens twice, once for candidate validation and once for output.

Risks:
- Instruction-length detection is heuristic and processor-version-specific; wrong pattern ordering can misclassify variable-length encodings before opcode matching even runs.
- `get_operand_value()` performs extra memory reads for extension words; partial-read behavior depends on `noerror` and can yield zero values during speculative validation.
- `disassemble()` uses string comparisons on opcode names for some formatting exceptions (`stc.w`, `cache`, `pref`, `pushsp`, `popsp`, `dbpush`), which is fragile if opcode naming changes.
- Register-list decoding aborts on unexpected `operand->shift` or unknown register mapping; malformed table data is fatal.
- Fallback printing emits raw `.short`/`.long` chunks, so ambiguous decode failures become opaque to users.

Study notes:
- Read `print_insn_v850()` first: it explains the variable-length front end and processor gating.
- Then trace `disassemble()` with one opcode row from `v850_opcodes` to see how operand flags drive both validation and syntax.
- The most subtle logic is memory-address formatting: `memop` marks the operand position where `disp[reg]` syntax begins, and several special cases override the generic comma/bracket rules.
