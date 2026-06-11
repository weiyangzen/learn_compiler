# Research: sources/bpf-next/arch/arm64/include/asm/stacktrace/common.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/stacktrace/common.h`
Purpose: generic arm64 unwinder state machine. It defines `stack_info`, `unwind_state`, stack-membership tests, destructive stack-consumption rules, and `unwind_next_frame_record()` which validates alignment, stack residency, and reads the next `{fp,lr}` pair. Risk: once a stack is “consumed” it is intentionally hidden from future transitions, so the unwinder only supports monotonic nesting.
