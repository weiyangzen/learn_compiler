# Research: sources/binutils-gdb/include/opcode/cris.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/cris.h`
- Purpose: CRIS opcode/register metadata plus CPU-version gating and decoder-specific constants for prefixes, branches, jumps, and special registers.
- Important symbols: `enum cris_insn_version_usage`, `struct cris_spec_reg`, `struct cris_support_reg`, `struct cris_cond15`, prefix/opcode constants like `BDAP_*`, `DIP_*`, `JUMP_*`, condition codes `CC_*`, `enum cris_imm_oprnd_size_type`, `enum cris_op_type`, and `struct cris_opcode`.
- Dependencies/configuration: self-contained aside from external tables (`cris_spec_regs`, `cris_opcodes`, `cris_cc_strings`, etc.). Uses a compatibility `const` fallback for non-ANSI environments.
- Integration role: gives both syntactic decode info (`match`, `lose`, `args`) and semantic classification (`cris_op_type`) for GDB/GAS/binutils. Version applicability is first-class for both instructions and special registers, so decoding/assembly can warn or reject based on CPU generation.
- Risks: the version enum includes several nuanced ranges (`v3p`, `v3_10`, `v10p`, `v32p`) and a warning-only state; backends must interpret them consistently. Some opcode constants encode legacy/compatibility quirks, especially around jump opcodes and NOP forms across v32/non-v32.
- Study notes: the header mixes three layers: architectural naming tables, raw opcode constants, and high-level opcode-table schema. The `args` field format is not explained here, so full operand parsing behavior must be studied in the implementation file.
