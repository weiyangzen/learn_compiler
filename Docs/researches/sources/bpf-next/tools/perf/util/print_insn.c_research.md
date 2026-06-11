# Research: sources/bpf-next/tools/perf/util/print_insn.c

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/print_insn.c`
Instruction-printing front end around capstone. It can print raw instruction bytes (`sample__fprintf_insn_raw`), infer 64-bit mode from the current DSO/machine (`is64bitip`), and disassemble a sample’s instruction bytes (`sample__fprintf_insn_asm`) with fallback to raw hex when capstone fails. Dependencies include capstone wrappers, perf sample/thread/machine/address-location types, and DSO helpers. Integration role: used where perf wants human-readable instruction payloads from sampled instruction bytes. Study note: architecture mode detection is heuristic when no DSO is available, so unknown-machine cases are worth checking if disassembly output looks wrong.
