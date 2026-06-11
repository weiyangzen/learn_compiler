# Research: sources/bpf-next/include/uapi/linux/hw_breakpoint.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hw_breakpoint.h`
Purpose: Minimal constants for hardware breakpoint length and access-type encoding.
Important symbols: `HW_BREAKPOINT_LEN_*`, `HW_BREAKPOINT_R/W/RW/X`, and `HW_BREAKPOINT_INVALID`.
Dependencies/integration: Standalone header likely shared with perf/ptrace-style breakpoint configuration paths.
Risks/study notes: `HW_BREAKPOINT_INVALID` is an intentionally invalid combination (`RW|X`), useful for validation logic.
