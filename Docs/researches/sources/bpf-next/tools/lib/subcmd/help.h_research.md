# Research: sources/bpf-next/tools/lib/subcmd/help.h

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/help.h`
Purpose: declares the command-list structures and help/listing APIs for the subcommand framework. Important symbols: `struct cmdnames`, nested flexible-array `struct cmdname`, `mput_char()`, and the list-management/query functions. Dependencies/integration: shared by help generation and callers that want to inspect command availability. Risks/study notes: comments assume sorted exclusion lists for `exclude_cmds()`, which is an API precondition not enforced by the type system.
