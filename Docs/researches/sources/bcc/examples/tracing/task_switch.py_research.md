# Research: sources/bcc/examples/tracing/task_switch.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/task_switch.py`
Purpose: user-space loader for `task_switch.c` that attaches a regex kprobe to `finish_task_switch` variants, waits briefly to generate events, then dumps the `stats` map. It demonstrates `src_file=` loading and symbol regex attachment.

Important symbols/configuration: `event_re=r'^finish_task_switch$|^finish_task_switch\.isra\.\d$'` handles compiler-generated symbol suffixes. Output iterates `b["stats"].items()` and prints `prev_pid -> curr_pid` counts.

Dependencies/integration/risk/study notes: it depends on the C file being in the working directory and on the scheduler symbol names matching the regex. The short synthetic wait means output volume is workload-dependent and often sparse.
