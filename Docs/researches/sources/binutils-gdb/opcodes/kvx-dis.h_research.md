# Research: sources/binutils-gdb/opcodes/kvx-dis.h

Source group: `group-000554-2044e0283c5a`
Grouped report: `Docs/researches/groups/group-000554-2044e0283c5a_research.md`

## `sources/binutils-gdb/opcodes/kvx-dis.h`

Purpose: public header for the KVX disassembler helper layer, especially unwind-oriented bundle decoding.

Important symbols/configuration:
- `KVX_GPR_REG_SP` and `KVX_GPR_REG_FP`: architectural register numbers used by prologue/epilogue recognition.
- `enum kvx_prologue_epilogue_insn_type`: semantic categories such as `ADD_SP`, `ADD_FP`, `GET_RA`, `SD/SQ/SO`, `CALL`, `RET`, `GOTO`, `CB`.
- `struct kvx_prologue_epilogue_insn`: decoded semantic record with immediate and up to three GPR references.
- `struct kvx_prologue_epilogue_bundle`: fixed-capacity collection of up to six recognized instructions from a bundle.
- Prototypes for `decode_prologue_epilogue_bundle` and `parse_kvx_dis_option`.

Dependencies:
- Includes `dis-asm.h` for `bfd_vma` and `disassemble_info`.
- Paired directly with `kvx-dis.c`.

Integration role:
- Exposes the non-textual analysis API used by unwind/prologue consumers.
- Also gives outside callers access to option parsing without needing internal implementation details.

Risks:
- Fixed-size arrays (`insn[6]`, `gpr_reg[3]`) encode assumptions about bundle structure and recognized operand counts.
- Header guard name `_KV3_DIS_H_` is slightly mismatched with file name/architecture family (`kvx`), suggesting historical renaming rather than clean naming.

Study notes:
- This header is small but important: it shows that `kvx-dis.c` is not only a pretty-printer; it is also a semantic decoder for stack-frame analysis.
- The enum names are the quickest guide to which instruction patterns the unwinder currently understands.
