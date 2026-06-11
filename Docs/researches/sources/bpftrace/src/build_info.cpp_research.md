# Research: sources/bpftrace/src/build_info.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/build_info.cpp`
- Purpose: emits a human-readable build capability report.
- Important symbols/configuration: `BuildInfo::report()`, compile-time feature flags `HAVE_BFD_DISASM`, `HAVE_LIBDW`, `HAVE_LIBSYSTEMD`, `HAVE_BLAZESYM`, `HAVE_DW_UNWIND`, plus LLVM version macros and `BPFTRACE_VERSION`.
- Dependencies/integration: purely compile-time introspection; likely used by CLI `--info`/diagnostics.
- Risks: report only reflects build-time features, not runtime availability of kernel/BTF/libbpf capabilities.
- Study notes: output is stable and line-oriented, useful for support/debug logs.
