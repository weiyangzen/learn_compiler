# Research: sources/binutils-gdb/opcodes/mt-dis.c

Source group: `group-000569-9c68bb00af3b`
Grouped report: `Docs/researches/groups/group-000569-9c68bb00af3b_research.md`

## `sources/binutils-gdb/opcodes/mt-dis.c`
- Purpose: generated disassembler front-end for MT. It reads instruction bytes, selects a matching `CGEN_INSN`, extracts fields, and prints mnemonic/operands using target-specific formatting hooks.
- Important symbols: `mt_cgen_print_operand`, `print_insn_normal`, `print_insn`, `read_insn`, `print_insn_mt`, and handler array `mt_cgen_print_handlers`. Formatting helpers `print_dollarhex` and `print_pcrel` are MT-specific customizations layered atop generic `print_normal`/`print_address`.
- Operand printing behavior: registers use `print_keyword` against `mt_cgen_opval_h_spr`; most immediates print as `$%lx`; PC-relative operands (`IMM16O`, `LOOPSIZE`) are rendered via `print_address`. Signedness is signaled by operand attrs but `print_dollarhex` still forces hex-with-dollar formatting.
- Integration flow: `print_insn_mt` caches `CGEN_CPU_DESC` instances by ISA/mach/endian tuple, opens them through `mt_cgen_cpu_open`, then initializes opcode/build tables via `mt_cgen_init_dis`. Matching uses `CGEN_DIS_LOOKUP_INSN` hash tables populated by `mt-opc.c`; extraction delegates to `CGEN_EXTRACT_FN` from `mt-ibld.c`.
- Dependency details: relies on `disassemble_info` callbacks for memory reads, errors, and address formatting; uses BFD arch/mach metadata to resolve `mach_name` passed into `mt_cgen_cpu_open`.
- Risks/study notes: the CPU descriptor cache stores `insn_endian` in the record but reuse comparison only checks ISA/mach/data-endian, not `insn_endian`; mixed instruction-endian reuse would be unsafe if ever exercised. Unknown instructions fall back to `*unknown*` and consume `default_insn_bitsize / 8`, so incorrect defaults would desynchronize disassembly.
