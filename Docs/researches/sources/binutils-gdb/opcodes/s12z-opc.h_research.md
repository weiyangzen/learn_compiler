# Research: sources/binutils-gdb/opcodes/s12z-opc.h

Source group: `group-000576-c7ffd278b61e`
Grouped report: `Docs/researches/groups/group-000576-c7ffd278b61e_research.md`

## `sources/binutils-gdb/opcodes/s12z-opc.h`
- Purpose: shared decoder/printer interface for S12Z. It defines the abstract memory-reader API, operator enum, operand classes, operand structs, and the `decode_s12z` prototype.
- Important symbols: `struct mem_read_abstraction_base`; `enum optr` including real mnemonics plus `OPBASE_*` discriminator hints; `enum op_reg_mutation`; `enum opnd_class`; base `struct operand` and typed operand subclasses for immediates, registers, simple memory, complex memory, and bitfields.
- Dependencies: BFD scalar types and `stdbool.h`.
- Integration role: `s12z-dis.c` uses these types to print operands, and `s12z-opc.c` uses them to allocate and return decoded instruction state.
- Risks: ownership is manual. The API contract explicitly requires callers to initialize `*n_operands` appropriately and free all returned operands; misuse would leak memory or print stale operands.
- Study notes: `osize` is central. It is attached to operands as decode-time metadata and later influences suffix printing and some memory/register formatting decisions.
