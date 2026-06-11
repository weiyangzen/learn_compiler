# Research: sources/bpftrace/src/CMakeLists.txt

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/CMakeLists.txt`
Purpose: central build graph for core libraries and executables. Important symbols/config: libraries `required_resources`, `compiler_core`, `runtime`, `libbpftrace`; executable `bpftrace`; `version_h` custom target; sanitizer flags; static vs shared-link branches for libbpf/libbcc/libdw/libbfd/libelf/systemd/pcap. Dependencies/integration: top-level integration point that wires runtime, AST, AOT, arch, symbol, tracefs, and utility subdirs into the final binary. Risks/study notes: static-link logic is complex and platform-sensitive, with imported static libraries and manual linker group/options; many feature flags materially change ABI/link closure.
