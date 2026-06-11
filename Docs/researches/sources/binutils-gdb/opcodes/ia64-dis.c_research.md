# Research: sources/binutils-gdb/opcodes/ia64-dis.c

Source group: `group-000551-ed87c7765c39`
Grouped report: `Docs/researches/groups/group-000551-ed87c7765c39_research.md`

## `sources/binutils-gdb/opcodes/ia64-dis.c`
Purpose: runtime IA-64 disassembler entrypoint for GNU opcodes.

Important symbols/configuration:
- `unit_to_type()`: maps template execution unit plus opcode bits to `enum ia64_insn_type`; special-cases some I/M units as A-type when `IA64_OP(opcode) >= 8`.
- `print_insn_ia64()`: reads a 16-byte bundle, extracts template/slots, selects the relevant slot by address offset, decodes opcode, and prints mnemonic/operands.
- Special operand reconstruction is inlined for `IA64_OPND_IMMU64`, `IA64_OPND_IMMU62`, and `IA64_OPND_TGT64`.
- Pretty-printers rename many AR/CR register numbers to architectural aliases (`ar.pfs`, `cr.ipsr`, etc.).

Dependencies:
- `disassemble.h`, `opcode/ia64.h`, BFD byte helpers, `ia64_templ_desc`, `elf64_ia64_operands`, `ia64_dis_opcode()`, `ia64_free_opcode()`.

Integration role:
- This is the consumer of the generated decode tables and operand descriptors. It turns bundle bits into the final textual assembly syntax, including predicates and stop markers `;;`.

Risks:
- Bundle decode is manually bit-sliced; any table/schema drift breaks disassembly silently into `data8`.
- `slotnum` adjustment for MLI template (`template_val == 2`) is subtle and affects return stride.
- Register alias maps are duplicated logic; architectural updates would require manual maintenance here.

Study notes:
- IA-64 bundles are always read little-endian regardless of target display endianness.
- Predicates are suppressed either by `IA64_OPCODE_NO_PRED` or when predicate register field is zero.
- Failure path prints raw `data8` rather than partial mnemonic output.
