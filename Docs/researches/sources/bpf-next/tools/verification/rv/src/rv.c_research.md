# Research: sources/bpf-next/tools/verification/rv/src/rv.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/verification/rv/src/rv.c`
**Purpose:** top-level CLI for the `rv` tool with `list` and `mon` subcommands. **Important symbols:** `stop_session`, signal handler `stop_rv()`, `should_stop()`, `rv_list()`, `rv_mon()`, `usage()`, `main()`. **Dependencies/integration:** delegates monitor control to `in_kernel.c` and tracing helpers; requires root. **Risks/study notes:** command handlers exit directly rather than returning, so this file is a dispatcher, not a library-style API.
