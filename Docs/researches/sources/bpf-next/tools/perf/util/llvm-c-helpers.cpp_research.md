# Research: sources/bpf-next/tools/perf/util/llvm-c-helpers.cpp

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/llvm-c-helpers.cpp`
C++ bridge to LLVM symbolization APIs for parts not exposed through a C interface. It owns a process-lifetime `LLVMSymbolizer`, implements `llvm_addr2line()` with optional inline-frame flattening into a C-friendly `llvm_a2l_frame[]`, and provides symbol-name helpers for code/data addresses with demangling delegated back to perf. Dependencies are LLVM DebugInfo/Symbolize, perf DSO demangling, Linux allocation helpers, and C/C++ ABI boundaries. Integration role is an alternate symbolization backend for perf’s C code without forcing the rest of the codebase into C++. Risks: static global symbolizer lifetime, mixed allocation domains (`strdup`, `calloc`, `zfree`), and subtle inline-name semantics noted in comments around LLVM demangling differences.
