# Research: sources/binutils-gdb/opcodes/tic6x-dis.c

Source group: `group-000579-3044d95c2a84`
Grouped report: `Docs/researches/groups/group-000579-3044d95c2a84_research.md`

## `sources/binutils-gdb/opcodes/tic6x-dis.c`
- Purpose: full TI C6x disassembler implementation for libopcodes, including generated table materialization plus decode/format logic for normal and compact instructions.
- Important symbols/configuration:
  - `tic6x_insn_format_table`, `tic6x_ctrl_table`, `tic6x_opcode_table`: built from included generated headers via macros like `FMT`, `CTRL`, `INSN`, `INSNU`.
  - `tic6x_field_from_fmt`: looks up a field descriptor by `tic6x_insn_field_id`.
  - `tic6x_field_width`, `tic6x_field_bits`: core bit extraction helpers, including support for fields split across multiple bit ranges.
  - `tic6x_extract_32`, `tic6x_extract_16`: endian-aware instruction extraction; 16-bit extraction also injects fetch-packet header bits (`sat`, `br`, `dsz`) into compact opcodes.
  - `tic6x_check_fetch_packet_header`: detects/decodes the 32-byte fetch-packet header format and fills `tic6x_fetch_packet_header`.
  - `print_insn_tic6x`: main entrypoint. Reads a full 32-byte fetch packet, determines 16 vs 32-bit instruction width, linearly matches against the opcode table, reconstructs predicate text, functional unit suffix, and operands, then prints the final assembly.
- Dependencies:
  - `opcode/tic6x.h` provides almost all structural types, enums, flags, and macros.
  - Included generated files `opcode/tic6x-insn-formats.h`, `opcode/tic6x-control-registers.h`, `opcode/tic6x-opcode-table.h` are essential data sources.
  - `disassemble.h` provides `disassemble_info` callbacks for memory reads and formatted output.
  - `libiberty.h` is used for utility macros such as token concatenation/stringification support.
- Integration role:
  - This is the architecture-specific `print_insn_*` hook consumed by objdump/gdb/libopcodes.
  - It resolves VLIW-specific presentation concerns: fetch packets, parallel bars, functional unit suffixes (`.L1`, `.D2X`, etc.), compact-instruction predicates, register-side selection, memory addressing syntax, control-register names, and SPLOOP-derived operand decoding.
  - It relies on opcode-table metadata rather than hardcoding per-instruction decode rules.
- Risks:
  - The decoder is heavily table-contract-driven and uses many `abort()` paths for inconsistencies; malformed metadata or unexpected encodings crash rather than degrade gracefully.
  - Matching is a linear scan over `tic6x_opcode_table` for every instruction.
  - Compact/fetch-packet logic is subtle and easy to regress: endian handling, logical vs physical halfword order, previous-instruction `p` bit lookup, and header-derived synthetic bits all interact.
  - Visible suspicious code: in the 16-bit SPLOOP back-search path, `tic6x_extract_16` is called with `&header` instead of `&search_fp_header`, which would inject header bits from the current packet rather than the searched packet.
  - Visible suspicious code: the `mem_scaled = false` condition checks `tic6x_coding_mem_offset_noscale` twice, so `tic6x_coding_mem_offset_minus_one_noscale` appears not to be handled distinctly here.
- Study notes:
  - Follow `print_insn_tic6x` in phases: packet read, width selection, opcode match, predicate decode, functional-unit resolution, operand reconstruction, print.
  - The operand decoder is best understood by grouping `coding_method` cases: constants, PC-relative, registers, memory forms, control registers, SPLOOP-derived special cases.
  - Many printed syntaxes are derived from side/crosspath state accumulated before operand formatting, so the functional-unit section is foundational.
