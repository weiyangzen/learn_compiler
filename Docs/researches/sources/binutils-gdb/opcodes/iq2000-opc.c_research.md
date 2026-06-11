# Research: sources/binutils-gdb/opcodes/iq2000-opc.c

Source group: `group-000554-2044e0283c5a`
Grouped report: `Docs/researches/groups/group-000554-2044e0283c5a_research.md`

## `sources/binutils-gdb/opcodes/iq2000-opc.c`

Purpose: machine-generated IQ2000 opcode database. It defines instruction formats, real instruction entries, alias/macro instruction entries, hash functions, and CPU-table initialization.

Important symbols/configuration:
- `CGEN_IFMT` instances such as `ifmt_add`, `ifmt_bgez`, `ifmt_cam36`: bit-layout descriptors listing participating fields and fixed-bit masks.
- `iq2000_cgen_insn_opcode_table[MAX_INSNS]`: canonical instruction set table, each entry pairing syntax, format, and base opcode value.
- `iq2000_cgen_macro_insn_table` and `iq2000_cgen_macro_insn_opcode_table`: alias/pseudo-instruction metadata and parse syntax for assembler-only forms.
- `asm_hash_insn[_p]` / `dis_hash_insn[_p]`: hashing front-ends used to populate mnemonic and decode lookup tables.
- `iq2000_cgen_init_opcode_table`: allocates macro `CGEN_INSN` objects, builds regexes, wires hash callbacks, and records `sizeof(CGEN_FIELDS)`.

Dependencies:
- `iq2000-desc.h` and `iq2000-opc.h` for field/operand enums and CPU descriptor layout.
- `libiberty.h` for `xmalloc`.
- CGEN runtime helpers like `iq2000_cgen_build_insn_regex`.

Integration role:
- Central declarative source for how IQ2000 instructions look syntactically and encode structurally.
- Feeds both assembler parsing and disassembler matching; the builder/extractor file uses the same operand names/fields.

Risks:
- The table contains duplicated mnemonics and Q10/IQ2000 variants with different encodings; correctness depends on external support filtering (`CGEN_VALIDATE_INSN_SUPPORTED` in the header).
- Some aliases intentionally set `NO_DIS`, so assembler-visible forms are not necessarily disassembler outputs.
- Macro instruction initialization heap-allocates `insns` with no visible free in this file; likely acceptable for process-lifetime tables, but it is persistent allocation.
- Large generated tables are hard to audit manually; instruction-order coupling with `CGEN_INSN_TYPE`/`MAX_INSNS` matters.

Study notes:
- Separate “real ISA entries” from “macro/alias entries”; they serve different consumers.
- The `ifmt_*` masks are the fastest way to understand which bits are fixed versus operand-controlled.
- Look for syntax variants like `${rd-rs}` and `${rt-rs}`; they explain why `iq2000-ibld.c` has merged-field operand handlers.
