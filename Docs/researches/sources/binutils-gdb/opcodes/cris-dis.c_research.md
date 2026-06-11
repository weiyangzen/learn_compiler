# Research: sources/binutils-gdb/opcodes/cris-dis.c

Source group: `group-000540-33465129ca22`
Grouped report: `Docs/researches/groups/group-000540-33465129ca22_research.md`

## `sources/binutils-gdb/opcodes/cris-dis.c`
- Purpose: Handwritten CRIS disassembler with version-aware matching, optional register-prefix formatting, prefix folding, and switch-table tracing.
- Important symbols: `struct cris_disasm_data` stores per-disassembler options; `get_opcode_entry` performs scored opcode lookup with cached tables; `cris_constraint` applies operand/prefix/version constraints; `bytes_to_skip` computes variable instruction length; `print_with_operands` renders syntax; `print_insn_cris_generic` is the shared decoder; `cris_get_disassembler` chooses the correct frontend by BFD mach and symbol style.
- Dependencies: `dis-asm.h`/`disassemble_info`, `opcode/cris.h` tables/constants from `cris-opc.c`, BFD machine ids, and libiberty helpers. It also relies on CRIS special-register metadata via `cris_spec_regs`/`cris_support_regs`.
- Integration role: this is the runtime CRIS pretty-printer used by objdump/GDB-style disassembly. It layers human-facing heuristics on top of the raw opcode table, especially for prefixes, register naming, branch targets, and case-jump decoding.
- Risks: several static globals/caches (`case_offset*`, `last_immediate`, opcode pointer tables) make behavior non-reentrant and stateful across calls. Prefix recognition is deliberately heuristic and intertwined with `cris_constraint`, so changes in opcode constraints can require cache-routing changes in `get_opcode_entry`. Partial memory reads are zero-padded before decode, which can temporarily mask truncation.
- Study notes: this file does not do simple table lookup. It first finds the “best” opcode by bit match plus constraint score, then optionally fuses a prefix instruction into the main instruction’s address mode. The switch-table tracing path is separate and can emit synthetic `case N:` lines instead of raw instructions.
