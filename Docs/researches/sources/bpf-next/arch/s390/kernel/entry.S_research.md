# Research: sources/bpf-next/arch/s390/kernel/entry.S

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/entry.S`
- Main low-level s390 entry/exit assembly: context switch, syscall path, program/external/IO/machine-check/restart handlers, early fault entry, KVM SIE entry/exit, speculation controls, stack validation, and lowcore save/restore choreography.
- Important symbols/macros include `__switch_to_asm`, `system_call`, `pgm_check_handler`, `INT_HANDLER`, `mcck_int_handler`, `restart_int_handler`, `CHECK_VMAP_STACK`, `BPON/BPOFF`, and the various `ALTERNATIVE` patches. This file is the architecture’s most ABI-sensitive execution core; every offset from `asm-offsets.c`, every lowcore field, and every mitigation patch point has correctness and security impact.
