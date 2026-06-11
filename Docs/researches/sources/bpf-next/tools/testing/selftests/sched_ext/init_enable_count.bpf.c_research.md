# Research: sources/bpf-next/tools/testing/selftests/sched_ext/init_enable_count.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/init_enable_count.bpf.c`
Purpose: counts how often `init_task`, `exit_task`, `enable`, and `disable` fire, and distinguishes fork-based from transition-based init paths. Key symbols: `init_task_cnt`, `exit_task_cnt`, `enable_cnt`, `disable_cnt`, `init_fork_cnt`, `init_transition_cnt`, and the corresponding callbacks. Integration: used by userspace to compare global vs partial-switch scheduler behavior. Study note: pure counter scheduler; no dispatch logic because it tests lifecycle callbacks only.
