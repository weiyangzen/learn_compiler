# Research: sources/bpf-next/tools/perf/util/symbol.h

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/symbol.h`
- Purpose: public symbol subsystem API and core data structure definitions.
- Important symbols/config: `struct symbol`, `struct ref_reloc_sym`, loader APIs (`dso__load*`, `dso__load_sym`), symbol tree helpers, build-id/debuglink readers, kcore extract/copy interfaces, SDT note structures/constants, and `PERF_ELF_C_READ_MMAP`.
- Dependencies: shared perf utility headers, optional libelf types, ELF constants, and `symbol_conf`.
- Integration role: contract between symbol producers/loaders and all consumers needing lookup, formatting, annotation, or kernel relocation metadata.
- Risks: broad header with many subsystem responsibilities; some APIs are only meaningful when libelf support exists but remain visible generally.
- Study notes: `struct symbol` stores `[start, end)` and packs several state bits (`idle`, `ignore`, `inlined`, `ifunc_alias`), which explains later duplicate-fixup and lookup behavior.
