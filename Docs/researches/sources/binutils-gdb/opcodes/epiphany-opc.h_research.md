# Research: sources/binutils-gdb/opcodes/epiphany-opc.h

Source group: `group-000543-6e147c4b7c47`
Grouped report: `Docs/researches/groups/group-000543-6e147c4b7c47_research.md`

## `sources/binutils-gdb/opcodes/epiphany-opc.h`
- Purpose: public generated header tying Epiphany opcode/operand metadata together for the CGEN-based assembler/disassembler.
- Important symbols: `EPIPHANY_RELAX_TYPES` enumerates assembler relaxation categories for branches, arithmetic immediates, moves, and load/store displacements; `CGEN_DIS_HASH_SIZE` and `CGEN_DIS_HASH(buf, value)` override disassembly hashing to use the low 4 bits of the first byte; `parse_shortregs` and `parse_branch_addr` are declared parser helpers; `CGEN_VERBOSE_ASSEMBLER_ERRORS` enables verbose assembly diagnostics.
- ABI/data model: `CGEN_INSN_TYPE` gives the generated instruction enum and `MAX_INSNS`; `struct cgen_fields` is the central transient operand container used by parse/insert/extract code, including split physical fields (`f_disp3`, `f_disp8`, `f_rd_x`, etc.) and synthesized logical fields (`f_disp11`, `f_imm16`, `f_rd6`, `f_sn6`, etc.).
- Dependencies: consumed directly by the opcode table (`epiphany-opc.c`) and builder/extractor (`epiphany-ibld.c`), and indirectly by any front end that manipulates `CGEN_FIELDS`.
- Integration role: this header defines the shared contract across parsing, encoding, decoding, and relaxation logic.
- Risks: enum ordering and field naming are effectively part of the generated interface; `struct cgen_fields` uses `long` for nearly everything, so host integer width can affect assumptions in surrounding generated code; the hash override is performance-sensitive and architecture-specific.
- Study notes: this is the best file for building a field map before reading the generated switches in `epiphany-ibld.c`. The distinction between logical operands and their split storage fields is explicit here.
