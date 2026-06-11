# Research: sources/binutils-gdb/include/opcode/visium.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/opcode/visium.h`
- Purpose: opcode/register/condition metadata for the Visium target, sufficient for encoding and decoding instructions.
- Important symbols: architecture enum/masks (`VISIUM_OPCODE_ARCH_*`, `def`, `gr5`, `gr6`), many field masks (`CC_MASK`, `CLASS1_INDEX_MASK`, etc.), `gen_reg_table`, `fp_reg_table`, `cc_table`, `enum addressing_mode`, and `opcode_table[]`.
- Encoding model: instructions are classified with `class0`..`class3`; each opcode entry combines mnemonic, abstract operand mode, raw bit pattern, and architecture support flags.
- Dependencies: relies on `ATTRIBUTE_UNUSED` being available from prior headers/config; no include guard is present in the snippet, so multiple inclusion behavior depends on includers.
- Integration role: central declarative source for GAS/binutils parsers and disassemblers; register/condition name tables let text syntax map to numeric fields.
- Risks/study notes: many encodings hardcode bit arithmetic inline, making mistakes easy to miss; several “special” constants (`BMD`, `BMI`, `DSI`, `ENI`, `RFI`) duplicate semantics already represented in the table; absence of comments for every `mode_*` consumer means you must read assembler/disassembler code to understand operand parsing rules fully.
