# Research: sources/bpf-next/arch/sparc/kernel/utrap.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/utrap.S`
- Purpose: dispatches user-installed trap handlers (`utraps`) or falls back to `bad_trap`.
- Important symbols/config: `utrap_trap`, `TI_UTRAPS`, `invoke_utrap`, trap-level save/restore of `%tstate/%tpc/%tnpc`.
- Dependencies/integration: depends on thread-local utrap table setup elsewhere and on `bad_trap()` in `traps_64.c`.
- Risks/study notes: the handler rewrites `%tnpc` directly and uses a `save` to build handler context. It is small, but it is on the user trap ABI boundary.
