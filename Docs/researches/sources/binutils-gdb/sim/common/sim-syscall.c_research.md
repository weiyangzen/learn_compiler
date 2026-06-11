# Research: sources/binutils-gdb/sim/common/sim-syscall.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-syscall.c`
- Purpose: generic target-system-call bridge through GDB’s `host_callback` syscall interface.
- Important symbols: `sim_syscall_read_mem`, `sim_syscall_write_mem`, `sim_syscall_multi`, `sim_syscall`, `CB_SYSCALL`, `cb_syscall`, `cb_target_to_host_syscall`.
- Dependencies: core memory buffer access, callback syscall API, engine halt APIs, trace macros.
- Integration role: packages syscall number/args plus target memory access callbacks so host-side emulation can service syscalls; handles special behavior for `exit` and `kill`.
- Risks: only certain behavior-affecting syscalls are handled specially; `kill` signal translation is still TODO; memory callbacks assume `sc->p1`/`p2` contain `SIM_DESC`/`SIM_CPU`.
- Study notes: this is the common syscall path for user/OS-emulating targets; reading with callback definitions would clarify which syscalls are actually supported.
