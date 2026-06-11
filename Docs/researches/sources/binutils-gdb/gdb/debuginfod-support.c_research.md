# Research: sources/binutils-gdb/gdb/debuginfod-support.c

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/debuginfod-support.c`
Purpose: implements GDB’s debuginfod client integration plus related CLI settings. With libdebuginfod disabled, query functions return `-ENOSYS`; with it enabled, the file manages a single global client, progress callbacks, session prompting (`ask` mode), URL/env handling, verbose progress, section-download gating, and four query entry points for source, debuginfo, executable, and section retrieval. Dependencies include libdebuginfod, GDB CLI/UI output, terminal-state switching, final-cleanup infrastructure, errno/scoped-fd helpers, and `DEBUGINFOD_URLS` environment handling. Integration role: on-demand fetch layer for missing artifacts, configurable through `set/show debuginfod ...` and maintenance commands. Risks/study notes: user interaction depends on `DEBUGINFOD_URLS` being set; prompt mode mutates the session-wide enable state; progress callback checks quit state and may cancel downloads; outcome printing intentionally downgrades most failures to “continue without”.
