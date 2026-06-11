# Research: sources/bpf-next/tools/perf/util/term.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/term.h`
Declares the terminal helpers and forward-declares `termios`/`winsize` to avoid pulling heavy system headers into every user. Integration role is narrow: shared ABI surface for TUI/interactive perf code. Study note: there is no restore helper here; callers must save and later reapply the old `termios`.
