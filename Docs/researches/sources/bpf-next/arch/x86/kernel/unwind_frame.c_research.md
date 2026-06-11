# Research: sources/bpf-next/arch/x86/kernel/unwind_frame.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/unwind_frame.c`
Purpose: frame-pointer-based kernel unwinder for x86 tasks, including special handling for entry code, encoded `pt_regs`, and last-frame edge cases.

- Important symbols: `unwind_get_return_address*()`, `update_stack_state()`, `unwind_next_frame()`, `__unwind_start()`, helpers for last/aligned/ftrace frames and `decode_frame_pointer()`.
- Core behavior: uses frame pointers or encoded `pt_regs` markers to walk stack frames safely across stack segments tracked by `get_stack_info()`.
- Dependencies: `task_pt_regs()`, `get_frame_pointer()`, `unwind_recover_ret_addr()`, stack metadata APIs, and `CONFIG_X86_32` / `CONFIG_X86_64` layout differences.
- Integration role: one backend behind generic unwind interfaces; exports return-address accessors and state initialization for stack traces.
- Risks: depends on valid frame-pointer conventions; detects but cannot always recover from concurrent stack mutation in non-current tasks, malformed frame pointers, or entry-code gaps.
- Study notes: the special casing around `last_frame`, aligned frames, and ftrace frames is key to unwinding across early boot/entry stubs.
