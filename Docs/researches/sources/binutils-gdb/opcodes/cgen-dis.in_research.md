# Research: sources/binutils-gdb/opcodes/cgen-dis.in

Source group: `group-000538-052df0a6de6c`
Grouped report: `Docs/researches/groups/group-000538-052df0a6de6c_research.md`

## `sources/binutils-gdb/opcodes/cgen-dis.in`
- Purpose: machine-generated template for target-specific CGEN disassemblers, including default operand printers, memory fetch, candidate matching, extraction, and CPU-descriptor caching.
- Important symbols: `print_normal`, `print_address`, `print_keyword`, and `print_insn_normal` are default emitters; `read_insn` fills `CGEN_EXTRACT_INFO`; `print_insn` matches a buffer against hashed candidates and invokes target extract/print hooks; `default_print_insn` reads the base/minimum instruction bytes; `print_insn_@arch@` manages `CGEN_CPU_DESC` caching by ISA/mach/endian and dispatches to `CGEN_PRINT_INSN`.
- Configuration model: uses many target hooks/macros such as `@arch@_cgen_cpu_open`, `@arch@_cgen_init_dis`, `CGEN_DIS_LOOKUP_INSN`, `CGEN_EXTRACT_FN`, `CGEN_PRINT_FN`, and optional `CGEN_COMPUTE_MACH`/`CGEN_COMPUTE_ISA`.
- Dependencies: generic CGEN descriptors/opcodes, `disassemble_info`, BFD architecture lookup, libiberty, and `UNKNOWN_INSN_MSG`.
- Integration role: this is the generic target entrypoint skeleton that concrete CGEN architectures instantiate; it handles descriptor reuse across calls and architecture/machine selection from `disassemble_info`.
- Risks: uses static caches (`cd_list`, `cd`, previous ISA/mach/endian), so reuse is process-global and not thread-safe; fallback for unknown instructions returns `default_insn_bitsize / 8`, which can hide decode ambiguity.
- Study notes: two-stage decode is key: hash/basemask prefilter first, then target extraction returns final bit length; the code also distinguishes data endianness from instruction endianness via `info->endian` vs `info->endian_code`.
