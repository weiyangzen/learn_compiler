# Research: sources/binutils-gdb/sim/common/cgen-trace.c

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-trace.c`
- Purpose: tracing and disassembly support for CGEN simulators.
- Important symbols/config: trace state buffers `trace_buf`, `bufptr`; APIs `cgen_trace_insn_init`, `cgen_trace_insn`, `cgen_trace_result`, `cgen_trace_printf`; disassembly helpers `sim_cgen_disassemble_insn`, `sim_disasm_read_memory`.
- Dependencies/integration: uses `trace_printf`, profiling cycle counters, opcode/disassembler infrastructure, and target-provided `CPU_DISASSEMBLER`.
- Risks: fixed-size global trace buffer with `vsprintf`; current instruction state is global, so heterogeneous/multi-CPU tracing is explicitly noted as a future concern.
- Study notes: this file glues semantic tracing and opcode-level pretty-printing together.
