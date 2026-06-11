# Research: sources/bpftrace/src/stdlib/CMakeLists.txt

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/CMakeLists.txt`
Purpose: builds the embedded standard library bundle by converting `.c`, `.h`, and `.bt` sources into generated headers and a `stdlib.cpp` registration unit. Important symbols/configuration: `file(GLOB_RECURSE ...)`, `add_stdlib_source`, `embed(...)`, `STDLIB_C_FILES`, `STDLIB_BT_FILES`, `STDLIB_MACROS`, and the exclusion of `stdlib.h`, public headers, and `*_test.bt` from the main source set. Dependencies: the `Embed` CMake module, libbpf headers, and `stdlib.cpp.in`. Integration: standardizes how bundled C/BPF sources and headers become embedded assets available to the compiler/runtime. Risks/study notes: globbing and regex-based macro extraction are convenient but brittle; macro discovery only scans top-level `.bt` files and the regex assumes a single-line `macro name(` signature.
