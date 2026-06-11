# Research: sources/bpf-next/tools/bpf/bpftool/jit_disasm.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/jit_disasm.c`
- Purpose: disassembles JITed native machine code for BPF programs, with either LLVM or libbfd backends selected at build time.
- Important symbols: backend-specific `init_context()`, `destroy_context()`, `disassemble_insn()`, plus shared `disasm_print_insn()` and `disasm_init()`.
- Configuration: compiled conditionally under `HAVE_LLVM_SUPPORT` and/or `HAVE_LIBBFD_SUPPORT`; JSON output is supported by tokenizing formatted disassembly into `"operation"` and `"operands"`.
- Dependencies: LLVM C disassembler APIs or GNU `bfd`/`dis-asm` APIs, plus BTF line info helpers from `main.h` (`btf_dump_linfo_*`).
- Integration role: backend utility used by bpftool program inspection flows to print JIT images with optional line info and opcode bytes.
- Risks: JSON formatting depends on backend string formatting/tokenization and is somewhat heuristic; LLVM cleanup pairing deserves scrutiny because `LLVMCreateDisasm*()` is paired here with `LLVMDisposeMessage(*ctx)` instead of a dedicated disassembler destroy call; libbfd backend depends on running executable path resolution via `/proc/self/exe`.
- Study notes: `disasm_print_insn()` is the stable cross-backend contract; backend sections mainly normalize output and symbol/address formatting.
