# Research: sources/bpf-next/lib/glob.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/glob.c`
- Purpose: minimal shell-style glob matcher exported to kernel users.
- Important symbols: `glob_match()` only.
- Dependencies: `<linux/glob.h>` for prototype/type exposure and module/export infrastructure.
- Integration role: intended for simple denylist/allowlist pattern matching where full pathname semantics or regex support are unnecessary.
- Risks: runtime is worst-case quadratic because matching uses local backtracking against the most recent `*`; malformed `[` classes degrade to literal matching rather than erroring.
- Study notes: supported metacharacters are `?`, `*`, `[ ... ]`, and `\`; character-class negation is glob-style `!`, not regex-style `^`; unlike shell pathname globbing, `/` and leading `.` are not special.
