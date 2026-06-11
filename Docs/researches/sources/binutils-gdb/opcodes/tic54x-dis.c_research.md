# Research: sources/binutils-gdb/opcodes/tic54x-dis.c

Source group: `group-000578-0b34af8fcf74`
Grouped report: `Docs/researches/groups/group-000578-0b34af8fcf74_research.md`

## `sources/binutils-gdb/opcodes/tic54x-dis.c`
- Purpose: disassembler for TMS320C54x, including template matching, extended multiword instructions, and parallel instruction formatting.
- Important symbols/configuration: `print_insn_tic54x`; lookup helpers `has_lkaddr`, `get_insn_size`, `tic54x_get_insn`; renderers `print_instruction`, `print_parallel_instruction`; operand string helpers `sprint_dual_address`, `sprint_indirect_address`, `sprint_direct_address`, `sprint_mmr`, `sprint_condition`, `sprint_cc2`.
- Dependencies: `opcode/tic54x.h` for instruction templates/macros (`FL_PAR`, `FL_EXT`, `XMEM`, `MOD`, `ARF`, etc.); `coff/tic54x.h` for symbol/register-related definitions; `disassemble.h`; libc/math/errno/stdlib.
- Integration role: fetches the first 16-bit word, finds a matching template, optionally fetches extension words depending on opcode shape and lk-addressing rules, then prints either one instruction or a `name || parname` pair.
- Risks: multiword matching depends on `has_lkaddr` heuristics; direct-address output is explicitly approximate (“guess what DP is”); operand formatting is large and branchy, with many architecture-specific cases packed into one function; unknown instructions are normalized through a fallback template rather than a hard failure.
- Study notes: unlike the SPU/TIC4X hash-based decoders, this one stays template-scan-based and compensates with more nuanced size/address-mode logic. The `enum optype` dispatcher in `print_instruction` is the key to reading the file.
