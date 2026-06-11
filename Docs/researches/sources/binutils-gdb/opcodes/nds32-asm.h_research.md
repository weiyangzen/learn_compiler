# Research: sources/binutils-gdb/opcodes/nds32-asm.h

Source group: `group-000570-ead9a862526c`
Grouped report: `Docs/researches/groups/group-000570-ead9a862526c_research.md`

## `sources/binutils-gdb/opcodes/nds32-asm.h`
- Purpose: public assembler/disassembler contract for the NDS32 opcode layer. It defines error codes, parse result codes, ISA/extension attribute bits, hardware-resource classes, operand/keyword/opcode structures, and entry points.
- Important symbols: `nds32_asm_desc_t` carries the caller callback `parse_operand`, result code, selected machine, and flags. `nds32_asm_insn_t` is the assembly result object with encoded word, matched opcode, relocation field, attributes, opaque `info`, and register def/use bitmap. `field_t`, `keyword_t`, and `opcode_t` describe the tables consumed by both assembler and disassembler.
- Configuration bits: `NASM_OPEN_ARCH_*` and `NASM_OPEN_REDUCED_REG` drive parser behavior; `NASM_ATTR_*` tags encode ISA level, extensions, branch/PC-relative/GP-relative status, reloc modifiers, and reduced-register eligibility.
- Dependencies/integration: includes no heavy logic itself, but its macros such as `OP6`, `ALU1`, `MISC`, `FPU_MEM`, and `AUDIO` depend on `opcode/nds32.h` bitfield constants. The extern table declarations make this the shared ABI between `nds32-asm.c` and `nds32-dis.c`.
- Risks: `NDS32_CORE_COUNT` is fixed to `1`, but many table APIs are written as if multi-core variants exist; extending this would touch many assumptions. `opcode_t->next` is mutable linkage state, so initialization order matters. Attribute bits are densely packed; callers must treat them as protocol, not ad hoc flags.
- Study notes: read this first to decode the meaning of `hw_res`, syntax markers, `defuse`, and the many `ATTR_*`/macro-generated base encodings used in the `.c` files.
