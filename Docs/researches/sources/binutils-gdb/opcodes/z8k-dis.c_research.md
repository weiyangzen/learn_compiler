# Research: sources/binutils-gdb/opcodes/z8k-dis.c

Source group: `group-000583-df54940b0232`
Grouped report: `Docs/researches/groups/group-000583-df54940b0232_research.md`

## `sources/binutils-gdb/opcodes/z8k-dis.c`
- Purpose: z8000 disassembler for both segmented (`z8001`) and non-segmented (`z8002`) modes. It fetches nibble-addressed instruction streams, matches them against `z8k_table`, extracts operands, reconstructs assembly text, and prints it.
- Important symbols/configuration: `instr_data_s` is the full decode state, including nibble/byte/word caches, decoded operand slots, and output buffer; `FETCH_DATA` and `fetch_data` lazily populate nibble-oriented caches with `setjmp`/`longjmp` error escape; `z8k_lookup_instr` scans `z8k_table` entries using `byte_info` classes such as `CLASS_BIT`, `CLASS_DISP`, `CLASS_REGN0`; `unpack_instr` decodes immediates, displacements, addresses, flags, conditions, and interrupt masks; `unparse_instr` converts decoded fields into final textual operands; `print_insn_z8001` / `print_insn_z8002` select segmented mode.
- Dependencies: requires `z8k-opc.h` with `DEFINE_TABLE` for the central instruction metadata (`z8k_table`, `CLASS_*`, `ARG_*` values). Uses `disassemble_info` for memory IO and output, and `libiberty` for `ARRAY_SIZE`.
- Integration role: this file is a classic metadata-driven decoder where the instruction table supplies both matching and operand semantics. Segmentation mode affects both address decoding and register naming (`r` vs `rr` in several operand classes).
- Risks: global `seg_length` makes decode state non-reentrant and ties length calculation to hidden global state. The nibble-based matching/extraction logic is dense; off-by-one errors would be hard to spot. Several operand/displacement formulas embed PC-relative arithmetic directly and must match table semantics exactly.
- Study notes: the main flow is `z8k_lookup_instr` → `unpack_instr` → `unparse_instr`. To study a specific operand class, inspect both its handling in `unpack_instr` and its rendering branch in `unparse_instr`; both halves are required to understand behavior.
