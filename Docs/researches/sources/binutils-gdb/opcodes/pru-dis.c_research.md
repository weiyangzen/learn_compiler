# Research: sources/binutils-gdb/opcodes/pru-dis.c

Source group: `group-000574-3ff2beeaf536`
Grouped report: `Docs/researches/groups/group-000574-3ff2beeaf536_research.md`

## `sources/binutils-gdb/opcodes/pru-dis.c`
Purpose: PRU target disassembler entrypoint and operand printer for GNU `opcodes`. It reads one 32-bit little-endian PRU instruction, resolves it against `pru_opcodes`, formats operands from the opcode’s arg template, and fills `disassemble_info` metadata such as branch/data classification.

Important symbols/configuration:
- `INSNLEN`: fixed PRU instruction width of 4 bytes.
- `pru_find_opcode(unsigned long opcode)`: linear scan over `pru_opcodes`; prefers `PRU_INSN_MACRO` aliases over real instructions, but explicitly ignores `PRU_INSN_LDI32` during matching.
- `pru_print_insn_arg_indreg` / `pru_print_insn_arg_reg`: register/subregister formatting via `pru_regs`, including indirect/postinc/predec modes.
- `pru_print_insn_arg(...)`: decodes operand template characters like `d/s/b/j/o/l/m/...` using `GET_INSN_FIELD`, `GET_BROFF_SIGNED`, `GET_BURSTLEN`, etc.
- `pru_disassemble(...)`: sets `disassemble_info` fields, prints mnemonic plus arguments, falls back to raw hex for unknown instructions.
- `print_insn_pru(...)`: public hook; fetches memory via `read_memory_func`, decodes with `bfd_getl32`, reports read failures through `memory_error_func`.

Dependencies:
- `opcode/pru.h` provides opcode table declarations, register table declarations, field extractors, selector constants, and mode constants.
- `disassemble.h` supplies `disassemble_info` callbacks and metadata fields.
- `bfd_getl32` from BFD handles endian-aware fetch.
- Optional ELF headers are included behind `!EMBEDDED_ENV`, but unused in the visible body.

Integration role:
- This is the PRU-specific runtime formatter paired with the table data in `pru-opc.c`.
- It relies on arg strings embedded in opcode definitions; operand semantics are therefore table-driven, not hardcoded per mnemonic.
- Address printing uses `print_address_func`, including PRU-specific “text offset” handling for `j` operands so labels remain meaningful across PMEM/DMEM-style address spaces.

Risks:
- `pru_find_opcode` is O(`NUMOPCODES`) for every instruction; acceptable for small tables, but strictly table-scan based.
- Macro preference can hide the underlying canonical encoding in disassembly output.
- Operand decoding is stringly typed: mismatches between `op->args` and field macros silently misrender output.
- `assert` guards register indexing only in non-`NDEBUG` builds.
- Unknown operand chars print `"unknown"` rather than failing loudly, which can mask table drift.

Study notes:
- The `j` case is the most target-specific formatting logic; it synthesizes a printable address from `IMM16 * 4` plus a high address region derived from `address`.
- `o` and `O` show two branch-offset encodings: signed quick-branch vs loop-relative jump offset.
- `l` and `n` show PRU’s mixed immediate/register bytecount encoding (`r0.bN` fallback).
