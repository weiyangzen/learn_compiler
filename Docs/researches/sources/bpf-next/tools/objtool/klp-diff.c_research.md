# Research: sources/bpf-next/tools/objtool/klp-diff.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/klp-diff.c`
- Purpose: livepatch diff engine that compares original vs patched objects and emits a patch object containing changed code, dependencies, and intermediate KLP metadata.
- Important symbols/config: symbol correlation (`correlate_symbols()`), checksum loading (`read_sym_checksums()`), change marking (`mark_changed_functions()`), cloning (`clone_symbol()`, `clone_reloc()`, `clone_special_sections()`), KLP metadata emission (`create_klp_sections()`), fake special-entry symbols (`create_fake_symbols()`).
- Dependencies: objtool ELF/warn/util/arch/livepatch headers, kernel livepatch external structs, `Module.symvers`, object checksum sections, relocation helpers.
- Integration role: first stage in livepatch module generation pipeline; rewrites needed references as regular or KLP relocations and emits `.init.klp_*`, `__klp_relocs`, copied imports, and only selected special-section entries.
- Risks/study notes: symbol correlation is heuristic-heavy (`demangled_name`, FILE symbol ordering, duplicate `sympos` hacks for `vmlinux.o`); relocation conversion mutates patched ELF relocation symbols in-place during processing; special-section handling depends on annotations/entsize/reloc patterns and will fail hard when metadata is missing.
