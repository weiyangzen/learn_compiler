# Research: sources/bpf-next/tools/net/ynl/ynltool/main.h

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/ynltool/main.h`
- Purpose: shared declarations/macros for `ynltool` sources.
- Important symbols: argument-walking macros (`NEXT_ARG`, `REQ_ARGS`, etc.), `HELP_SPEC_OPTIONS`, globals for JSON/output state, `struct cmd`, and prototypes for `do_page_pool()` / `do_qstats()`.
- Dependencies: `json_writer.h`, standard libc headers.
- Integration role: centralizes small CLI framework pieces used by each subcommand source.
- Risks/study notes: macros mutate `argc/argv` directly and assume caller-local variables named that way; convenient but easy to misuse.
