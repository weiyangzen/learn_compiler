# Research: sources/bpf-next/tools/perf/util/llvm.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/llvm.h`
- Purpose: public interface for LLVM-based addr2line and disassembly helpers.
- Important symbols:
  - `llvm__addr2line(...)`
  - `symbol__disassemble_llvm(...)`
- Dependencies: forward declarations only; concrete implementation lives in `llvm.c`.
- Integration role: isolates LLVM support behind a small API so callers can compile regardless of backend choice.
- Risks: none in the header itself beyond API coupling to perf-specific types like `struct inline_node` and `struct annotate_args`.
- Study notes: use this header to find all perf call sites that opt into LLVM instead of binutils-based tooling.
