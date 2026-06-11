# Research: sources/binutils-gdb/opcodes/mips-formats.h

Source group: `group-000566-32f01e447954`
Grouped report: `Docs/researches/groups/group-000566-32f01e447954_research.md`

## `sources/binutils-gdb/opcodes/mips-formats.h`

Purpose: this header is a macro DSL for constructing `mips_operand` descriptor objects. It lets opcode files define operand semantics concisely inside `decode_*_operand` switch statements instead of manually instantiating every operand structure.

Important symbols/configuration:
- Integer operand builders: `INT_BIAS`, `INT_ADJ`, `UINT`, `SINT`, `HINT`, `BIT`, `MAPPED_INT`, `MSB`.
- Register operand builders: `REG`, `OPTIONAL_REG`, `MAPPED_REG`, `OPTIONAL_MAPPED_REG`, `REG_PAIR`.
- PC-relative builders: `PCREL`, `JUMP`, `JALX`, `BRANCH`.
- Misc builders: `SPECIAL`, `PREV_CHECK`.
- The macros define block-local `static const` operand objects and `return` their embedded base `mips_operand` pointer.
- Several macros use compile-time array-size assertions via `ARRAY_SIZE`, especially for mapped register/int tables.

Dependencies:
- Requires `libiberty.h` for `ARRAY_SIZE`.
- Assumes operand structure definitions, enum tags like `OP_INT`, `OP_REG_GP`, `OP_PCREL`, and booleans are already visible from earlier includes such as `opcode/mips.h`.
- It is consumed directly by operand decoders like `decode_micromips_operand`.

Integration role:
- This header is the shared constructor layer that normalizes how operand descriptors are declared across MIPS-family opcode files.
- It centralizes subtle fields such as signedness, bias, shift, PC-relative alignment, optional registers, and map-backed compressed register sets.

Risks:
- It is macro-heavy and control-flow-heavy: each macro contains a `return`, so it only makes sense in very specific contexts.
- Many calculations use `(1 << SIZE)` on plain integers; the visible code assumes operand widths stay in a safe range.
- `REG_PAIR(MAP)` depends on a naming convention requiring arrays `MAP1` and `MAP2`.
- Because descriptors are returned as pointers to static objects, the design is efficient and safe for reuse, but easy to misunderstand when debugging.

Study notes:
- This file is best read alongside a decoder like `decode_micromips_operand`; the macros are not useful in isolation.
- `PCREL` is especially important because it packs both integer decoding rules and branch/jump ISA-bit behavior into one descriptor family.
- The compile-time assertions are part of the contract: mapping-array length is intended to be mechanically tied to encoded bit width.
