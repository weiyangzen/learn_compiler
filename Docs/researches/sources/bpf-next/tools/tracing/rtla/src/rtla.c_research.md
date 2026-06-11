# Research: sources/bpf-next/tools/tracing/rtla/src/rtla.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/rtla.c`
- Purpose: top-level command dispatcher for the `rtla` binary.
- Important symbols/config: `run_command()` recognizes `osnoise`, `hwnoise`, and `timerlat`; `rtla_usage()` prints versioned command help.
- Dependencies/integration: delegates immediately into the command-specific `*_main()` functions, which are expected to `exit()`.
- Risks/study notes: intentionally thin; alias-style invocation is supported by trying command dispatch starting at `argv[0]` before normal subcommand parsing.
