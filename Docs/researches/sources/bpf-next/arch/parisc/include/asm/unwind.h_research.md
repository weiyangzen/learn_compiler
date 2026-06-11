# Research: sources/bpf-next/arch/parisc/include/asm/unwind.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/unwind.h`
Purpose: unwind table metadata and unwinder API for backtracing.

Important symbols/configuration:
- `MAX_UNWIND_ENTRIES` is 30.
- `struct unwind_table_entry` is a dense bitfield format matching PA-RISC ABI unwind descriptors.
- `struct unwind_table` stores registration metadata.
- `struct unwind_frame_info` tracks current/previous SP/IP and task context.
- Declares registration and stepping APIs.

Dependencies/integration:
- Used by stacktrace, exception unwinding, blocked-task tracing.

Risks/study notes:
- Bitfield layout is ABI-derived and compiler-layout-sensitive.
- Backtrace depth is capped.
- Header only exposes SP/IP/RP/R31, not full register-state recovery.
