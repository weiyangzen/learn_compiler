# Research: sources/bpftrace/cmake/BuildBPF.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/BuildBPF.cmake`
- Purpose: Custom CMake function for producing BPF-related intermediate artifacts: bitcode, GCC-built object with BTF, linked binary with DWARF, raw `.BTF`, and function lists.
- Important symbols/configuration: `bpf(NAME ...)` function, required tools (`gcc`, `bpftool`, `pahole`, `llvm-objcopy`, `clang`, `nm`, `awk`).
- Dependencies/integration: Used by the build to prepare embedded/test BPF assets with both LLVM and GCC/pahole paths.
- Risks and study notes: The comments explain the non-obvious split pipeline: LLVM for BPF bitcode, GCC+pahole for correct BTF/DWARF artifacts; custom targets avoid multi-consumer custom-command races.
