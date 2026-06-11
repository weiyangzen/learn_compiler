# Research: sources/bpf-next/tools/lib/subcmd/subcmd-config.h

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/subcmd-config.h`
Purpose: declares the shared config struct for subcommand execution and paging. Important symbols: `struct subcmd_config` fields `exec_name`, `prefix`, `exec_path`, `exec_path_env`, `pager_env`, plus external `subcmd_config`. Dependencies/integration: central global state carrier for libsubcmd components. Risks/study notes: no synchronization or encapsulation; all consumers assume single-process, one-configuration usage.
