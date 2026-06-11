# Research: sources/binutils-gdb/include/opcode/aarch64.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/opcode/aarch64.h`
- Purpose: primary shared ABI for AArch64 opcode tables, feature modeling, operand metadata, assembly/disassembly structures, and encode/decode helpers in libopcodes/binutils.
- Important symbols/config: massive `aarch64_feature_bit` enum plus bitset macros (`AARCH64_FEATURE`, `AARCH64_ARCH_FEATURES`, merge/clear predicates); operand classes/codes/qualifiers; instruction classes and opcode enums; `struct aarch64_opcode`, `aarch64_opnd_info`, `aarch64_inst`, error/sequence structs; flag bits like `F_ALIAS`, `F_SCAN`, subclass flags, and public functions such as `aarch64_opcode_encode`, `aarch64_decode_insn`, `aarch64_print_operand`.
- Dependencies/integration: depends on `bfd.h`, `dis-asm.h`, stdint/assert/stdlib, external opcode/system-register tables, and downstream assembler/disassembler logic. This is the core contract between opcode tables, parsers, encoders, verifiers, and pretty-printers.
- Risks: highly ABI-sensitive header with many parallel enums/tables that must stay synchronized with implementation files; replication macros currently assume three 64-bit words for feature storage; many comments explicitly warn about sync requirements with table definitions elsewhere.
- Study notes: break study into layers: feature sets, operand taxonomy, opcode metadata, runtime instruction representation, then diagnostics. `struct aarch64_opcode` is the center of the design.
