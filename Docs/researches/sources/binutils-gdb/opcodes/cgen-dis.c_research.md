# Research: sources/binutils-gdb/opcodes/cgen-dis.c

Source group: `group-000538-052df0a6de6c`
Grouped report: `Docs/researches/groups/group-000538-052df0a6de6c_research.md`

## `sources/binutils-gdb/opcodes/cgen-dis.c`
- Purpose: generic CGEN disassembler-side hash-table support that indexes instructions by encoded base bits instead of mnemonics.
- Important symbols: `count_decodable_bits` counts mask population; `add_insn_to_hash_chain` keeps per-bucket lists sorted by decreasing specificity; `build_dis_hash_table` populates tables from built-in and runtime-added instructions; `cgen_dis_lookup_insn` performs lazy initialization and bucket lookup.
- Configuration model: target supplies `dis_hash_p`/`dis_hash`; both raw buffer bytes and base instruction value are prepared because targets may hash on either; runtime-added instructions are merged with built-ins.
- Dependencies: uses `opcode/cgen.h`, BFD bit packing (`bfd_put_bits`), and libiberty allocation.
- Integration role: paired with `cgen-dis.in`; generated target disassemblers use these hash buckets to get plausible candidate instructions before calling extraction logic.
- Risks: correctness depends on `CGEN_INSN_BASE_MASK` quality and on specificity ordering, since overlapping encodings are disambiguated by “more decodable bits first”; hash population is descriptor-local and lazy.
- Study notes: this file is the disassembler analogue of `cgen-asm.c`, but it adds specificity sorting, which is important for instruction subsets/special cases.
