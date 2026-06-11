# Research: sources/binutils-gdb/sim/ppc/igen.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/igen.c`
- Purpose: the PPC instruction-generator executable that reads decode/cache/instruction tables and emits generated headers/C for semantics, decode, icache, model, support, and itable code.
- Important symbols: global generation knobs (`hi_bit_nr`, `insn_bit_size`, `code`, `generate_expanded_instructions`, `icache_size`, `generate_smp`); `print_function_name`; `gen_*_{h,c}` families; `main` CLI parser driving table loading and file emission.
- Dependencies: build-time tooling only; uses `lf`, `table`, `filter`, `ld-cache`, `ld-decode`, `ld-insn`, and `gen-*` backends.
- Integration role: produces key simulator source files consumed by the runtime build; `local.mk` runs it with the opcode/decode tables.
- Risks/study notes: option parsing is dense and mixes “generation mode” bits; `-I` is repurposed here for include directories, not icache size despite usage text also mentioning icache size elsewhere; some code paths retain historical flags and naming mismatches.
