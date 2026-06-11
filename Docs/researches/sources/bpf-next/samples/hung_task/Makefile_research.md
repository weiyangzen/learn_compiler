# Research: sources/bpf-next/samples/hung_task/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/hung_task/Makefile`
- Purpose: builds the hung-task testing module.
- Key config: `CONFIG_SAMPLE_HUNG_TASK` selects `hung_task_tests.o`.
- Integration: module exposes debugfs files that deliberately create lock-induced long sleeps.
