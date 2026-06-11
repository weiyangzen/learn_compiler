# Research: sources/binutils-gdb/opcodes/epiphany-ibld.c

Source group: `group-000543-6e147c4b7c47`
Grouped report: `Docs/researches/groups/group-000543-6e147c4b7c47_research.md`

## `sources/binutils-gdb/opcodes/epiphany-ibld.c`
- Purpose: machine-generated CGEN builder/extractor for Epiphany operands. It turns `CGEN_FIELDS` values into encoded instruction bits and reverses that process during disassembly.
- Important symbols: `insert_normal` and `extract_normal` are the generic bitfield pack/unpack helpers; `insert_insn_normal` and `extract_insn_normal` walk the syntax stream and delegate per-operand work; `epiphany_cgen_insert_operand` / `epiphany_cgen_extract_operand` are the large operand switchboards; `epiphany_cgen_get_*_operand` and `epiphany_cgen_set_*_operand` expose typed access to `CGEN_FIELDS`; `epiphany_cgen_init_ibld_table` wires all handlers into `CGEN_CPU_DESC`.
- Operand layout details visible here: several logical operands are split across physical fields, such as `DISP11 -> f_disp8 + f_disp3`, `IMM16 -> f_imm_27_8 + f_imm8`, and 6-bit register operands like `RD6/RN6/RM6/SN6/SD6 -> low 3 bits + high extension field`. PC-relative branches (`SIMM8`, `SIMM24`) are encoded as `(target - pc) >> 1` and decoded as `value * 2 + pc`.
- Dependencies: CGEN core types/macros, `bfd_vma`, endian helpers (`cgen_get_insn_value`, `cgen_put_insn_value`), disassembler memory callbacks via `CGEN_EXTRACT_INFO`, and Epiphany operand/field enums from `epiphany-desc.h` / `epiphany-opc.h`.
- Integration role: this is the bit-encoding layer used after parsing operands and before emitting bytes, and conversely after raw instruction fetch and before pretty-printing operands.
- Risks: many code paths `abort()` on unexpected configuration or unknown operand ids; range checking uses `long` / `unsigned long`, so host-width assumptions matter; generated duplication means the same split-field logic appears in multiple operand aliases and must stay consistent with descriptor tables; extraction return codes are noted in comments as not fully well-defined.
- Study notes: read this together with `epiphany-opc.h`’s `struct cgen_fields` and `epiphany-opc.c`’s syntax/opcode tables. The fastest way to understand one operand is to trace its case in `epiphany_cgen_insert_operand`, then the matching case in `epiphany_cgen_extract_operand`.
