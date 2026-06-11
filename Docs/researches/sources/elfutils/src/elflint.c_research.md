# Research: sources/elfutils/src/elflint.c

Source group: `group-004719-2ee61976bf7a`
Grouped report: `Docs/researches/groups/group-004719-2ee61976bf7a_research.md`

## `sources/elfutils/src/elflint.c`
- Purpose: `elflint` is a strict ELF/AR validator. It walks ELF files and archive members, then checks ELF header fields, program headers, sections, symbols, relocations, dynamic tags, versioning data, notes, GNU attributes, and some exception-handling layout.
- Important symbols/configuration: global run-state like `error_count`, `be_strict`, `be_quiet`, `is_debuginfo`, `gnuld`, `shnum`, `phnum`, `shstrndx`, `scnref`; CLI parsing in `parse_opt`; top-level flow `main -> process_file -> process_elf_file`; large checker family such as `check_elf_header`, `check_program_header`, `check_sections`, `check_symtab`, `check_dynamic`, `check_rela/check_rel/check_relr`, `check_verneed/check_verdef/check_versym`, `check_note_section`, `check_attributes`.
- Dependencies: heavily uses `libelf`/`gelf` plus elfutils internals from `libebl`, `libdw`, `libdwfl`, and internal headers like `libelfP.h`, `libeblP.h`, `libdwP.h`; machine/OS-specific validation is delegated through many `ebl_*` hooks.
- Integration role: this is the repository’s deep ABI/spec conformance checker. Other tools inspect or display ELF state; `elflint` is the one that codifies “should this file be considered structurally/spec-correct?” including GNU-ld and separate-debuginfo exceptions.
- Risks: large mutable global state makes it non-reentrant; many rules are policy-heavy rather than purely structural; multiple `XXX TODO`/special-case branches show known coverage gaps; behavior depends on backend support and on internal elfutils APIs, not just public `libelf`.
- Study notes: read it in phases: file/archive dispatch, ELF header normalization (`SHN_XINDEX`, `PN_XNUM`, decompression), program-header checks, section loop, then per-section validators. The `gnuld` and `is_debuginfo` branches explain many otherwise surprising exceptions.
