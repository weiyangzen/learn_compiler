# Research: sources/bpf-next/tools/perf/util/llvm.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/llvm.c`
- Purpose: optional LLVM-backed helpers for `perf annotate`: source lookup via `llvm__addr2line()` and instruction disassembly via `symbol__disassemble_llvm()`.
- Important symbols/config:
  - `HAVE_LIBLLVM_SUPPORT` gates the entire implementation.
  - `llvm__addr2line()` wraps external `llvm_addr2line()` and converts returned inline frames into perf `inline_node` entries with `new_inline_sym()` and `inline_list__append()`.
  - `init_llvm()` performs one-time `LLVMInitializeAll*()` setup.
  - `symbol_lookup_callback()` does not resolve names directly; it captures branch and PC-relative load target addresses into `symbol_lookup_storage`.
  - `symbol__disassemble_llvm()` reads code with `dso__read_symbol()`, creates an LLVM disassembler from arch/triple info, applies style options, disassembles instruction-by-instruction, and appends annotation lines.
- Dependencies: perf annotation/symbol/map/DSO/srcline infrastructure, `llvm-c` disassembler APIs, plus helper functions like `llvm_name_for_code()` and `llvm_name_for_data()`.
- Integration role: this is a fallback/alternative disassembly path when external `objdump` is not requested; it enriches annotated assembly with source lines and symbolic branch/data comments.
- Risks:
  - Behavior degrades to `-1` without LLVM linkage.
  - Inline unwind failure path returns `0` after append failure, which may look like “no inlines” rather than a hard error.
  - Arch handling is selective: x86 gets explicit triplets, others rely on `args->arch->name` and limited feature handling.
- Study notes: trace the data flow `dso__read_symbol()` -> `LLVMDisasmInstruction()` -> `disasm_line__new()` -> `annotation_line__add()`; the callback-based branch/data annotation is the key LLVM-specific detail.
