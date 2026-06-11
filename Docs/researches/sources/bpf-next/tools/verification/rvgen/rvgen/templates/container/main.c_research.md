# Research: sources/bpf-next/tools/verification/rvgen/rvgen/templates/container/main.c

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/container/main.c`
Kernel module skeleton that registers an `rv_monitor` with static metadata only. Important symbols are `rv_%%MODEL_NAME%%`, `register_%%MODEL_NAME%%()`, and `unregister_%%MODEL_NAME%%()`. It depends on `linux/rv.h` and the generated header; risk is that `.enable/.disable/.reset` are all `NULL`, so this is only a registration wrapper.
