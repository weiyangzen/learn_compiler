# Research: sources/bpf-next/tools/objtool/include/objtool/klp.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/klp.h`
- Purpose: livepatch-specific constants, section names, and command entrypoints.
- Important symbols: `SHF_RELA_LIVEPATCH`, `SHN_LIVEPATCH`, `KLP_*_SEC` names, `struct klp_reloc`, `cmd_klp_diff()`, `cmd_klp_post_link()`.
- Dependencies: kernel livepatch ABI conventions.
- Integration role: shared contract between diff/post-link stages and emitted intermediate/final ELF layout.
- Risks/study notes: section-name constants are effectively ABI; changes would break toolchain stage handoff.
