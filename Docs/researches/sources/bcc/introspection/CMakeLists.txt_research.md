# Research: sources/bcc/introspection/CMakeLists.txt

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/introspection/CMakeLists.txt`
Purpose: build configuration for the `bps` introspection utility. It selects include paths and link libraries depending on whether an external libbpf package is used.

Important symbols/configuration: options `INSTALL_INTROSPECTION` and `BPS_LINK_RT`; `bps_libs_to_link` prefers `bpf-shared ${LIBBPF_LIBRARIES}` when `CMAKE_USE_LIBBPF_PACKAGE && LIBBPF_FOUND`, otherwise `bpf-static`, then appends `elf z` and optionally `rt`. `add_executable(bps bps.c)` and `install(TARGETS bps ...)` finish the target.

Dependencies/integration/risk/study notes: this file bridges the legacy BCC tree and libbpf-backed introspection functionality. The include-path branch shows that `bps.c` is expected to compile both against bundled libbpf UAPI headers and packaged libbpf installs.
