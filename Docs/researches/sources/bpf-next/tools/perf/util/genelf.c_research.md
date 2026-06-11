# Research: sources/bpf-next/tools/perf/util/genelf.c

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/genelf.c`
- Purpose: generates a minimal ELF image for JITed code, including `.text`, symbol tables, build-id, and optional unwind/debug sections.
- Important symbols/config:
  - Static section-name string table and minimal two-entry `symtab`.
  - `blake2s_update_tagged()` hashes code/symtab/strtab with tagged prefixes to build a reproducible GNU build-id.
  - `jit_add_eh_frame_info()` emits `.eh_frame` and `.eh_frame_hdr`.
  - `jit_write_elf()` is the main constructor.
- Dependencies: libelf ABI, architecture/endian macros from `genelf.h`, BLAKE2s, jitdump debug/unwind payload layout, optional libdw debug augmentation.
- Integration role: converts runtime JIT metadata into ELF artifacts consumable by perf’s symbolization/unwinding pipeline.
- Risks:
  - Several section indexes (`e_shstrndx`, `sh_link`) are hard-coded and depend on exact section creation order.
  - `load_addr` is unused in the base path except optional debug generation.
  - Symbol table and note buffers are static/global, so reentrancy/thread-safety is weak.
- Study notes:
  - Study section ordering carefully; debug/unwinding options change indices.
  - This code is ABI-heavy: libelf return checks and section header fields matter more than general C structure.
