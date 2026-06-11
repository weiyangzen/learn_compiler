# Research: sources/binutils-gdb/opcodes/epiphany-dis.c

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/epiphany-dis.c`
- Purpose: CGEN-generated Epiphany disassembler frontend and generic operand printer.
- Important symbols: `epiphany_print_insn` performs base fetch and sizing; custom printers `print_postindex`, `print_simm_not_reg`, `print_uimm_not_reg`; operand dispatcher `epiphany_cgen_print_operand`; setup `epiphany_cgen_init_dis`; generic printers `print_normal`, `print_address`, `print_keyword`, `print_insn_normal`; low-level read/decode helpers `read_insn`, `print_insn`; public entrypoint `print_insn_epiphany`.
- Dependencies: Uses CGEN tables and extract/lookup machinery from `epiphany-desc.h`/`epiphany-opc.h`, plus BFD arch lookup and libopcodes callback APIs.
- Integration role: Runtime disassembler for Epiphany, with CPU-descriptor caching keyed by ISA/mach/endian. `disassemble.c` dispatches to `print_insn_epiphany`.
- Risks: CPU descriptor caching is static process-global state; changes in `info->private_data`, mach, or endian must match cache keys precisely. Unknown instructions fall back to `*unknown*` and default instruction size, so bad table matches can affect stream resynchronization.
- Study notes: The decode path first hashes possible instructions from the raw bytes, then validates base masks, extracts fields, and prints syntax-driven output. PC-relative operands are printed through `print_address_func` when operand attrs mark them as reloc/PC-relative.
