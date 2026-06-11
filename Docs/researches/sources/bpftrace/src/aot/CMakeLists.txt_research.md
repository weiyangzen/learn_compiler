# Research: sources/bpftrace/src/aot/CMakeLists.txt

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/aot/CMakeLists.txt`
Purpose: build AOT support library and optionally the runtime shim executable. Important config: always builds `aot` static lib; only builds `bpftrace-aotrt` when `LIBBCC_BPF_CONTAINS_RUNTIME` is true; links `aotrt` against runtime/arch/ast/util/cxxdemangler_stdlib and optional pcap. Dependencies/integration: plugs AOT generation/loading into the overall build; depends on `version_h` and `LIBELF`. Risks/study notes: feature gate means AOT runtime availability depends on BCC flavor; linker/static sanitizer options mirror main binary and can diverge if not kept in sync.
