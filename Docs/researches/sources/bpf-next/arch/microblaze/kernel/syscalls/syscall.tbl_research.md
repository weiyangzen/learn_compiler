# Research: sources/bpf-next/arch/microblaze/kernel/syscalls/syscall.tbl

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/syscalls/syscall.tbl`
Authoritative MicroBlaze syscall-number map. It fixes numbering, ABI name, and implementation symbol for legacy 32-bit calls, time32/time64 transitions, socket syscalls, new syscalls up through `rseq_slice_yield`, and many `sys_ni_syscall` holes; this table is the ABI source of truth, so renumbering is effectively forbidden.
