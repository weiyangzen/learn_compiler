# Research: sources/binutils-gdb/sim/common/sim-syscall.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-syscall.h`
- Purpose: public declarations for syscall helpers and the default cb_syscall memory callbacks.
- Important symbols: `sim_syscall`, `sim_syscall_multi`, `sim_syscall_read_mem`, `sim_syscall_write_mem`.
- Dependencies: forward-declared `cb_syscall` and `host_callback`, `SIM_CPU`.
- Integration role: lets target code invoke host-emulated syscalls in normalized or split-result form.
- Risks: comments note exit is handled here unlike raw `cb_syscall`; callers relying on raw callback semantics need to know that distinction.
- Study notes: concise API surface; the comments are the main behavior contract.
