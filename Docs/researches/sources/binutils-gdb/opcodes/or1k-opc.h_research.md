# Research: sources/binutils-gdb/opcodes/or1k-opc.h

Source group: `group-000573-83acca48a07f`
Grouped report: `Docs/researches/groups/group-000573-83acca48a07f_research.md`

## `sources/binutils-gdb/opcodes/or1k-opc.h`
Purpose: machine-generated OR1K opcode header shared by CGEN-generated assembler/disassembler code. It declares instruction IDs, field storage, and OR1K-specific hash policy.

Important symbols/configuration: `CGEN_DIS_HASH(buffer, value) ((value >> 26) & 0xff)` makes disassembly bucket by top opcode bits; `CGEN_VALIDATE_INSN_SUPPORTED` enables machine applicability checks; `CGEN_INSN_TYPE` enumerates every visible OR1K instruction; `MAX_INSNS` is derived from the last enum entry. `struct cgen_fields` stores extracted/inserted instruction fields including split immediates and D32 FP register encodings.

Dependencies: requires CGEN core declarations (`CGEN_CPU_DESC`, `CGEN_INSN`) from included OR1K/CGEN headers upstream.

Integration role: consumers use the enum indices and `struct cgen_fields` layout to align opcode tables, operand extraction, and semantic operand instance tables across generated OR1K sources.

Risks: because field storage uses `long`, host-width assumptions matter; any generator change in field order or enum order must propagate consistently across all generated OR1K files.

Study notes: the `CGEN_INIT_*` macros are empty here, so OR1K does not need target-specific parse/insert/extract/print preinitialization in this generated layer.
