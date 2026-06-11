# Research: sources/bpftrace/CMakeLists.txt

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/CMakeLists.txt`
- Purpose: Top-level build definition for bpftrace, dependency discovery, feature gating, and subdirectory wiring.
- Important symbols/configuration: Version triplet `0.26.0`, options like `STATIC_LINKING`, `ENABLE_SKB_OUTPUT`, `USE_SYSTEM_LIBBPF`, LLVM bounds (`18..22` except Debug), `BPFTRACE_FLAGS`, and subdirs `src/tests/tools/man`.
- Dependencies/integration: Centralizes all custom `Find*.cmake` modules, libbpf/libbcc/LLVM/Clang discovery, and compile flags.
- Risks and study notes: LLVM version policy changes with build type; vendored libbpf is preferred and system libbpf must be static; several features are opportunistic (`LIBDW`, `LIBPCAP`, `LIBBLAZESYM`, DW unwind).
