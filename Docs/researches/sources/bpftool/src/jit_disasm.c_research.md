# Research: sources/bpftool/src/jit_disasm.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/jit_disasm.c`
- Purpose: JIT image disassembly backend abstraction for bpftool, printing machine code emitted by BPF JITs using either LLVM’s disassembler C API or libbfd, with optional JSON tokenization and optional line-info annotation.
- Important symbols/config: compile-time split on `HAVE_LLVM_SUPPORT` vs `HAVE_LIBBFD_SUPPORT`; `disasm_print_insn()` is the public entry point and wraps backend init, per-instruction decode, line-info lookup, and opcode dumping.
- Dependencies/integration: consumes BTF/`bpf_prog_linfo` for source-line display, uses the shared `json_writer`, and in the libbfd path depends on symbol/address printing compatibility glue from `tools/dis-asm-compat.h`.
- Risks/study notes: the LLVM path’s `destroy_context()` calls `LLVMDisposeMessage(*ctx)` even though `ctx` is a disassembler context, which looks like the wrong destructor; JSON operand splitting is heuristic (`strtok` over spaces/comma/parens) and may mis-shape complex instruction syntaxes; backend availability is compile-time, not runtime.
