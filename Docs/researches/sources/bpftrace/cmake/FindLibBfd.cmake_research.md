# Research: sources/bpftrace/cmake/FindLibBfd.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/FindLibBfd.cmake`
- Purpose: Finds libbfd/libopcodes and determines disassembler API details.
- Important symbols/configuration: `LIBBFD_STATIC`, `LIBIBERTY_LIBRARIES`, `LIBSFRAME_LIBRARIES`, and `LIBBFD_INIT_DISASM_INFO_FOUR_ARGS_SIGNATURE`.
- Dependencies/integration: Enables BFD-backed disassembly in the main build.
- Risks and study notes: Static libbfd requires many extra manual link dependencies; compile-check probes the `init_disassemble_info` signature.
