# Research: sources/binutils-gdb/gas/config/tc-m32c.h

Source group: `group-000186-9f7ff4a9cef5`
Grouped report: `Docs/researches/groups/group-000186-9f7ff4a9cef5_research.md`

## `sources/binutils-gdb/gas/config/tc-m32c.h`
- Macro glue layer that connects generic GAS hooks to the M32C backend implementation in `tc-m32c.c`.
- Sets target identity/configuration: `TC_M32C`, `TARGET_ARCH bfd_arch_m32c`, `TARGET_FORMAT "elf32-m32c"`, `TARGET_BYTES_BIG_ENDIAN 0`, `LISTING_HEADER`, and `H_TICK_HEX 1`.
- Wires custom hooks for start-of-line handling, fix application, fix adjustability, relocation forcing, constant fixups, relax scanning, and PC-relative base computation.
- `TC_START_LABEL` is customized to allow suffixes like `:Z`, `:S`, `:Q`, and `:G` to be parsed as instruction modifiers instead of labels, via `m32c_is_colon_insn`.
- `NOP_OPCODE` depends on the selected BFD machine, so the same backend header covers M16C and M32C opcode differences.
- Risks: behavior is macro-driven and tightly coupled to `.c` implementation details; label parsing semantics are nonstandard and easy to break if `m32c_is_colon_insn` changes.
