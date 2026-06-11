# Research: sources/bpf-next/tools/perf/util/symsrc.h

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/symsrc.h`
- Purpose: defines `struct symsrc`, the container describing one symbol-bearing file/image.
- Important symbols/config: fields for file name/fd/type and, under libelf, open `Elf*`, ELF header, `.opd`, `.symtab`, `.dynsym`, `adjust_symbols`, and `is_64_bit`; APIs `symsrc__init/destroy`, `symsrc__has_symtab`, `symsrc__possibly_runtime`.
- Dependencies: DSO type enum and optional libelf/gelf types.
- Integration role: shared abstraction passed into `dso__load_sym()` so debug info and runtime image can be treated separately.
- Risks: callers must pair init/destroy correctly; semantics differ sharply between full and minimal builds.
- Study notes: the split between symbol source and runtime source is central to later address adjustment logic in `symbol-elf.c`.
