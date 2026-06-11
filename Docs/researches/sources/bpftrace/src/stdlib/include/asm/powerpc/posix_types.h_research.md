# Research: sources/bpftrace/src/stdlib/include/asm/powerpc/posix_types.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/powerpc/posix_types.h`
Purpose: PowerPC overrides either `__kernel_old_dev_t` on 64-bit or `__kernel_ipc_pid_t` on 32-bit before including generic POSIX types. Important symbols/configuration: `__powerpc64__` split. Dependencies: `asm-generic/posix_types.h`. Integration: small but necessary PowerPC ABI adjustment point in the embedded header set. Risks/study notes: arch-conditional typedef overrides like this can quietly affect structure and syscall compatibility.
