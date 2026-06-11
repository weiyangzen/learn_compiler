# Research: sources/binutils-gdb/include/opcode/dlx.h

Source group: `group-000485-c84ea3dfae07`
Grouped report: `Docs/researches/groups/group-000485-c84ea3dfae07_research.md`

## `sources/binutils-gdb/include/opcode/dlx.h`
- Purpose: compact DLX opcode table header that assigns raw opcode/function constants and publishes a mnemonic table (`dlx_opcodes`) with operand-format strings.
- Important symbols: ALU function macros (`ADDF`, `SUBF`, `SEQF`, etc.), top-level opcode macros (`JOP`, `ADDIOP`, `LWOP`, etc.), `struct dlx_opcode { name, opcode, args; }`, `dlx_opcodes[]`, and `num_dlx_opcodes`.
- Dependencies/integration: the `args` DSL is the key integration point for parser/encoder logic: `a/b/c` map register fields, `i/I/D/d` map immediates/PC-relative fields, `N` means no operands, `P` supports register-or-immediate macros. The static table is self-contained in this header.
- Risks: `LDSTBU`, `LDSTHU`, and `LDST` are empty macro placeholders; `num_dlx_opcodes` is defined in the header with external linkage-looking syntax, which is dangerous if included by multiple translation units; there is no include guard in the visible snippet; comments note mismatches between textbook and RTL behavior, so architectural truth is already split.
- Study notes: distinguish architectural instructions from assembler macros like `mov`, `movu`, `call`, and `retr`. The final dummy entry is intentional API behavior so table walkers can safely inspect `i + 1`.
