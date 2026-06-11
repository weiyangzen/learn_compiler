# Research: sources/binutils-gdb/opcodes/dis-init.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/dis-init.c`
- Purpose: Zero-initialize and seed a `disassemble_info` with default libopcodes callbacks and baseline metadata.
- Important symbols: `init_disassemble_info` sets unknown BFD flavour/arch/endian defaults, installs `buffer_read_memory`, `perror_memory`, generic address/symbol callbacks, initializes stream/printf hooks, and resets styled-output state.
- Dependencies: Depends on `dis-asm.h`, `bfd.h`, and helper functions from `dis-buf.c`.
- Integration role: Standard constructor-like setup before target-specific customization through `disassemble_init_for_target`.
- Risks: Callers must still fill architecture/endian/buffer fields appropriately; otherwise later decode and buffer reads will misbehave.
- Study notes: `endian_code` is initialized to match `endian`, but some targets override instruction endianness separately later.
