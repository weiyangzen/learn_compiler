# Research: sources/binutils-gdb/opcodes/m32r-desc.h

Source group: `group-000560-d86ebf2ba4b3`
Grouped report: `Docs/researches/groups/group-000560-d86ebf2ba4b3_research.md`

## `sources/binutils-gdb/opcodes/m32r-desc.h`
Purpose: generated public descriptor header for the M32R CGEN target. It publishes architecture constants, enum spaces, attribute accessors, and type IDs used by all other generated M32R files.

Important symbols/configuration: `CGEN_ARCH`, `HAVE_CPU_M32RBF/HAVE_CPU_M32RXF/HAVE_CPU_M32R2F`, `CGEN_MIN_INSN_SIZE`, `CGEN_MAX_INSN_SIZE`, `CGEN_INT_INSN_P`, `CGEN_MNEMONIC_OPERANDS`, enum sets for mach/isa/pipeline, operand/hardware/ifield enums, and attribute accessor macros like `CGEN_ATTR_CGEN_OPERAND_RELOC_VALUE`.

Dependencies: `opcode/cgen.h` is included after these enums/macros so CGEN core types see the target-specific definitions.

Integration role: this header is the ABI contract between the generated data tables and the generated algorithms. Switch statements in asm/dis/ibld use these enum ordinals directly, so the header anchors their shared numbering.

Risks: enum order is semantic, not cosmetic. Any mismatch between this header and generated table initializers would break indexing. `CGEN_INT_INSN_P=1` drives encoding/extraction strategy elsewhere, so changing it would ripple through the whole target.

Study notes: this file tells you the global constraints quickly: M32R instructions are 2 to 4 bytes, mnemonic operands are enabled, and operand/hardware attributes are encoded as boolean/nonboolean bitfields.
