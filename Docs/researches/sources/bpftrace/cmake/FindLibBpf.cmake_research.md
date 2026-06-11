# Research: sources/bpftrace/cmake/FindLibBpf.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/FindLibBpf.cmake`
- Purpose: Finds libbpf either as a system static library or builds/imports the vendored submodule.
- Important symbols/configuration: `USE_SYSTEM_LIBBPF`, vendored build outputs under `${CMAKE_CURRENT_BINARY_DIR}/libbpf`, parsed `LIBBPF_VERSION_MAJOR/MINOR`.
- Dependencies/integration: Core dependency for both runtime and embedded stdlib BPF code.
- Risks and study notes: System libbpf must be static by design; vendored headers are installed during configure time because generated embedded code depends on them early.
