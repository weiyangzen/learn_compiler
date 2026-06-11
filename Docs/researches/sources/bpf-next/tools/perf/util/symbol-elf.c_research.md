# Research: sources/bpf-next/tools/perf/util/symbol-elf.c

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/symbol-elf.c`
- Purpose: full ELF-backed symbol loader for perf, including build-id/debuglink reading, symtab/dynsym loading, PLT synthesis, kernel/kcore handling, and SDT note parsing.
- Important symbols/config: `symsrc__init()`, `dso__load_sym()`, `dso__synthesize_plt_symbols()`, `filename__read_build_id()`, `kcore_copy()`, `kcore_extract__create()`, `get_sdt_note_list()`, plus many ELF filters/helpers (`elf_sym__is_function`, `elf_section_by_name`, `elf_read_program_header`).
- Dependencies: libelf/gelf, optional libbfd fallback, compression helpers, DSO/map/machine abstractions, kallsyms/module parsing, kernel note formats, temp-file/LZMA handling for `.gnu_debugdata`.
- Integration role: this is the feature-complete backend selected when libelf is available; it populates DSO symbol trees, synthesizes missing PLT entries, validates build-ids, and supports kernel core extraction/copy workflows.
- Risks: large amount of architecture-specific heuristic logic; many silent fallback paths return `0` rather than hard failure; temp-file use in `/tmp` for `.gnu_debugdata`; extensive pointer arithmetic and ELF structure assumptions increase fragility on malformed inputs.
- Study notes: symbol loading separates a “symbols source” from a “runtime source” so file offsets can be derived even when debuginfo differs from the mapped image; kernel handling is special because sections/maps may need remapping and relocation adjustment; x86 PLT and IFUNC logic is a major special case.
