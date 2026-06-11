# Research: sources/bpf-next/tools/perf/util/capstone.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/capstone.c`
- Purpose: Capstone-based disassembly backend for perf annotate and instruction printing, with optional `dlopen` indirection.
- Important symbols/config: wrapper functions `perf_cs_open/option/disasm/free/close`; `capstone_init`; `capstone__fprintf_insn_asm`; `symbol__disassemble_capstone`; PowerPC fallback `symbol__disassemble_capstone_powerpc`.
- Dependencies: Capstone C API, perf annotate/disasm/map/symbol/thread machinery, `dso__read_symbol`, namespace-aware file access, and optional `LIBCAPSTONE_DLOPEN`.
- Integration role: provides in-process disassembly when available, enriches x86 operands with resolved symbol names, and builds `disasm_line` lists consumed by annotation UI/sort logic.
- Risks: architecture support is partial; x86-specific detail printing depends on `CS_OPT_DETAIL`; mid-stream decode failures discard all generated lines and fall back to objdump; PowerPC path currently stores raw 32-bit words rather than real Capstone-decoded text.
- Study notes: `print_capstone_detail` resolves RIP-relative globals only; `symbol__disassemble_capstone` refuses to run when external `objdump_path` is configured, preserving existing tool preference.
