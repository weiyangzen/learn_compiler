# Research: sources/bpf-next/tools/testing/selftests/bpf/test_ftrace.sh

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_ftrace.sh`
- **Purpose:** Drives `function_graph` tracing around selected `test_progs` subtests.
- **Key symbols/config:** Chooses tracing mount (`/sys/kernel/tracing` vs debugfs fallback), helper functions for reset/start/stop, sets `set_graph_function` to `bpf_prog_test*`.
- **Dependencies/integration/risk notes:** Integration role is manual/automation support for tracing fentry/fexit test execution. It directly writes tracing control files and assumes sufficient privilege.
