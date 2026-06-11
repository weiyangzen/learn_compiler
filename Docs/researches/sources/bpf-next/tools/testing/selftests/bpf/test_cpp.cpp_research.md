# Research: sources/bpf-next/tools/testing/selftests/bpf/test_cpp.cpp

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_cpp.cpp`
- **Purpose:** C++ compilation/linkage smoke test for libbpf APIs and generated skeleton headers.
- **Key symbols/config:** Templated RAII `Skeleton<T>` wrapper; `try_skeleton_template()` exercises open/load/attach/detach; `main()` also touches `libbpf`, `bpf`, `btf`, skeleton open/load, and `bpf_enable_stats`.
- **Dependencies/integration/risk notes:** Includes generated skeletons `test_core_extern.skel.h` and `struct_ops_module.skel.h`. It is more about C++ usability of libbpf-generated APIs than functional BPF logic; dummy `dump_printf` ignores BTF dump output by design.
