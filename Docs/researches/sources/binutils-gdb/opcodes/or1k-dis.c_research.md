# Research: sources/binutils-gdb/opcodes/or1k-dis.c

Source group: `group-000572-0969cc15ac74`
Grouped report: `Docs/researches/groups/group-000572-0969cc15ac74_research.md`

## `sources/binutils-gdb/opcodes/or1k-dis.c`
- Machine-generated CGEN disassembler frontend for or1k. It reads instruction bytes, matches them against the CGEN instruction tables, extracts operands, and prints assembly text.
- Important symbols:
  - `print_regpair` implements the visible formatting rule for virtual double-register operands, deriving `rN,rN+1` or `rN,rN+2` from bit 5.
  - `or1k_cgen_print_operand` is the operand printer switch for all exposed operand kinds.
  - `print_normal`, `print_address`, `print_keyword`, and `print_insn_normal` are generic formatting helpers.
  - `read_insn`, `print_insn`, `default_print_insn`, `print_insn_or1k` form the decode pipeline.
  - `or1k_cgen_init_dis` wires opcode/build tables and print handlers into the CPU descriptor.
- Dependencies:
  - Relies on `or1k-desc.h` for descriptor metadata and operand enums, `or1k-opc.h` for opcode-table initialization, BFD/disassembler callbacks from `disassemble_info`, and generic CGEN matcher/extractor macros.
- Integration role:
  - This is the entry point exported to callers via `print_insn_or1k`.
  - It uses cached `CGEN_CPU_DESC` instances keyed by ISA/mach/endian, then delegates matching to `CGEN_DIS_LOOKUP_INSN` and extraction to `CGEN_EXTRACT_FN`.
  - Formatting is table-driven through syntax strings from `or1k_cgen_insn_table`.
- Risks:
  - The static CPU-descriptor cache (`cd_list`, `cd`, `prev_*`) is process-global and never freed here; that is typical for disassemblers but worth noting.
  - Cache lookup compares ISA/mach/endian but not `insn_endian` in the reuse branch, even though it is tracked in `prev_insn_endian` and used during open.
  - Unknown instructions fall back to `*unknown*` and return default instruction size, which can hide why matching failed.
  - Address printing trusts extracted values and `print_address_func`; branch/displacement mistakes upstream will present as plausible addresses.
- Study notes:
  - Read this together with `or1k_cgen_extract_operand` in `or1k-ibld.c`; extraction semantics define what gets printed.
  - The syntax walker in `print_insn_normal` shows how CGEN separates mnemonic text from operand rendering.
  - `print_regpair` is one of the few target-specific formatting behaviors not fully table-driven.
