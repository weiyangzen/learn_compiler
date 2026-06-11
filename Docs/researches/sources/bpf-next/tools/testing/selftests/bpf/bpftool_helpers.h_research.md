# Research: sources/bpf-next/tools/testing/selftests/bpf/bpftool_helpers.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bpftool_helpers.h`
- Purpose: declaration header for the bpftool helper functions and a max command-length constant.
- Important symbols: `MAX_BPFTOOL_CMD_LEN`, `run_bpftool_command()`, `get_bpftool_command_output()`.
- Dependencies/integration: paired with `bpftool_helpers.c`.
- Risks/study notes: simple API; the header itself does not expose the shell-execution caveat from the implementation.
