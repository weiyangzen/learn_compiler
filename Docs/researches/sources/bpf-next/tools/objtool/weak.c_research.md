# Research: sources/bpf-next/tools/objtool/weak.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/weak.c`
- Purpose: weak fallback implementations when ORC or KLP subcommands are not linked in.
- Important symbols: weak `orc_dump()`, `orc_create()`, `cmd_klp()`, `UNSUPPORTED()` macro.
- Dependencies: objtool public headers and stdio/errno.
- Integration role: permits reduced objtool builds without unresolved symbols.
- Risks/study notes: returns `ENOSYS` after printing; behavior is user-visible capability gating, not silent omission.
