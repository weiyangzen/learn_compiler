# Research: sources/bpf-next/include/linux/restart_block.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/restart_block.h`
Purpose: common syscall restart bookkeeping shared across restartable syscalls. `struct restart_block` stores an architecture scratch word, restart function pointer, and a union with syscall-specific saved state for futex, nanosleep, and poll; `enum timespec_type` and `do_no_restart_syscall()` are also exposed. Integration role is between syscall implementations, signal interruption, and arch return-to-user logic. Risk: this is low-level ABI-adjacent state; each union member must exactly match the restart path’s expectations.
