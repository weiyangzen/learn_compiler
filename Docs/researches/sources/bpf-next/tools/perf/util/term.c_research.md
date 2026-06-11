# Research: sources/bpf-next/tools/perf/util/term.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/term.c`
Small terminal utility implementation: `get_term_dimensions()` resolves rows/cols from `LINES`/`COLUMNS`, then `ioctl(TIOCGWINSZ)`, then hardcoded `25x80`; `set_term_quiet_input()` switches stdin to non-canonical, no-echo polling mode. Depends on libc, `termios`, and optional `TIOCGWINSZ`. Risk is minimal error handling: `tcgetattr`/`tcsetattr` return values are ignored, so callers must assume best-effort terminal state changes.
