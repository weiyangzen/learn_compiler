# Research: sources/bpf-next/tools/lib/subcmd/run-command.h

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/run-command.h`
Purpose: public process-execution API and `child_process` descriptor. Important symbols: error code enum `ERR_RUN_COMMAND_*`, `IS_RUN_COMMAND_ERR`, the fd/stdio semantics in the `child_process` comment, and flags `RUN_COMMAND_NO_STDIN`, `RUN_EXEC_CMD`, `RUN_COMMAND_STDOUT_TO_STDERR`. Dependencies/integration: shared by pager and any tool launching helper commands. Risks/study notes: the header explicitly states that `start_command()` closes some provided fds even on errors, so callers must follow its ownership model carefully.
