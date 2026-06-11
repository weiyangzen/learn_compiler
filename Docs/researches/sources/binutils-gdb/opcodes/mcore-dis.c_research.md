# Research: sources/binutils-gdb/opcodes/mcore-dis.c

Source group: `group-000562-18b1e50cbbbd`
Grouped report: `Docs/researches/groups/group-000562-18b1e50cbbbd_research.md`

## `sources/binutils-gdb/opcodes/mcore-dis.c`
- Purpose: implements `print_insn_mcore`, the M*Core disassembler entry point for GNU opcodes.
- Important symbols: `imsk[]` maps each `mcore_opclass` to its decode mask; `grname[]` and `crname[]` provide printed register/control-register names; `isiz[]` gives load/store scaling for the `LS` class.
- Dependencies/configuration: defines `STATIC_TABLE` and `DEFINE_TABLE` before including `mcore-opc.h`, so this translation unit owns the concrete `mcore_table[]` opcode data. It also depends on `disassemble.h` callbacks and `bfd` endianness constants via `disassemble_info`.
- Decode flow: reads one 16-bit instruction with `read_memory_func`, applies endianness, linearly scans `mcore_table[]` using `imsk[opclass]`, prints `.short` for unknown encodings, and otherwise formats operands by `switch (opclass)`.
- Integration role: this is a consumer of the M*Core opcode table. `mcore-opc.h` supplies mnemonic/opclass/encoding metadata; this file turns that metadata plus raw bytes into textual assembly, including symbolized branch targets via `print_address_func`.
- ABI/binary-tooling details: branch classes compute PC-relative targets directly from instruction bits; `LR` and `LJ` fetch 32-bit literals from address pools and temporarily clear `info->stop_vma` to permit those extra reads across symbol boundaries.
- Risks: decode is O(n) over the opcode table; alias/duplicate rows depend on table order; `abort()` is used for impossible endianness; literal-pool decoding performs extra memory reads and can emit partial output on read failure; unsupported future opclasses fall back to “undecoded operands” rather than hard failure.
- Study notes: the key to understanding this file is the contract between `mcore_opclass`, `imsk[]`, and the operand-printing `switch`. Most behavior here is table-driven; the special cases worth reading closely are `BR`, `BL`, `LR`, `LJ`, and `OPSR`.
