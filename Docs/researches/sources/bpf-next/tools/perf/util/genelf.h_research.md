# Research: sources/bpf-next/tools/perf/util/genelf.h

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/genelf.h`
- Purpose: architecture/endian abstraction layer and API declaration for JIT ELF generation.
- Important symbols/config:
  - `jit_write_elf()` and conditional `jit_add_debug_info()`.
  - Compile-time architecture selection maps host arch macros to ELF machine/class constants.
  - `GEN_ELF_ENDIAN` derives target endianness from compiler macros.
  - 32/64-bit libelf type/function macro remapping.
  - `GEN_ELF_TEXT_OFFSET` places `.text` immediately after ELF and program headers, aligned to 16.
- Dependencies: libelf types via includers, Linux math alignment macro.
- Integration role: makes `genelf.c` portable across perf-supported host architectures.
- Risks:
  - Host-architecture selection means emitted ELF matches the build host, not an arbitrary target.
  - Unsupported architectures fail at compile time.
- Study notes:
  - Useful reference for how perf abstracts libelf’s 32/64-bit API split.
