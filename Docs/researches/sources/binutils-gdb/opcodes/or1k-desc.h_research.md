# Research: sources/binutils-gdb/opcodes/or1k-desc.h

Source group: `group-000572-0969cc15ac74`
Grouped report: `Docs/researches/groups/group-000572-0969cc15ac74_research.md`

## `sources/binutils-gdb/opcodes/or1k-desc.h`
- Machine-generated public descriptor header for the or1k CGEN backend. It defines the compile-time contract shared by the descriptor, disassembler, and instruction builder.
- Important configuration/constants:
  - `CGEN_ARCH or1k`, `HAVE_CPU_OR1K32BF`, `CGEN_INSN_LSB0_P 1`, `CGEN_MIN_INSN_SIZE 4`, `CGEN_MAX_INSN_SIZE 4`, `CGEN_INT_INSN_P 1`.
  - These establish fixed-width 32-bit instructions, LSB0 bit numbering, and integer-based instruction representation.
- Important symbols:
  - Architectural enums for exceptions, SPR groups, SPR register indices, SPR field positions/sizes/masks, and opcode subspaces.
  - CGEN enums for `MACH_ATTR`, `ISA_ATTR`, `IFIELD_TYPE`, `CGEN_HW_TYPE`, `CGEN_OPERAND_TYPE`, and instruction/operand/ifield/hardware attribute indices.
  - Accessor macros like `CGEN_ATTR_CGEN_IFLD_*`, `CGEN_ATTR_CGEN_HW_*`, `CGEN_ATTR_CGEN_OPERAND_*`, `CGEN_ATTR_CGEN_INSN_*`.
  - External declarations for `or1k_cgen_ifld_table`, attribute tables, keyword tables, and `or1k_cgen_hw_table`.
- Dependencies:
  - Includes `opcode/cgen.h` after defining target-local enums/macros so generic CGEN code can bind to this architecture.
  - Used directly by the generated `.c` files and any consumer needing operand/hardware/opcode identities.
- Integration role:
  - Serves as the ABI-like schema for all generated or1k opcode logic.
  - Encodes the numeric identities that must stay consistent across decoding, printing, extraction, and instruction construction.
- Risks:
  - The header is dense and enum-heavy; a single shifted value in the source CGEN description would silently ripple through all generated code.
  - `SPR_REG_INDICES` is very large and sparsely structured; mistakes around these constants would be hard to spot in review.
  - `CGEN_INSN_LSB0_P 1` is easy to miss but critical for all bitfield math in `or1k-ibld.c`.
- Study notes:
  - Treat this file as the symbol map for the other three files.
  - When reading extraction/insertion code, look up operand and ifield enum meanings here first.
  - The opcode subgroup enums explain why many encodings share the same top-level opcode with subfields selecting the concrete instruction.
