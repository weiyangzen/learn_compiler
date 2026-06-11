# Research: sources/bpf-next/arch/microblaze/lib/uaccess_old.S

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/microblaze/lib/uaccess_old.S`
Provides `__copy_tofrom_user(char *to, char *from, int len)`, an older assembly user-copy routine with exception-table fixups for faulting accesses. It returns `0` on success or remaining bytes on fault.

There are three paths: aligned word copy, a PAGE_SIZE-specialized unrolled path using `COPY`/`COPY_80`, and byte copy for unaligned cases. It emits `__ex_table` entries for every faultable load/store so page faults can recover at labels `0` or `33`. Dependencies are Linux exception-table handling and MicroBlaze calling/register conventions. Risks: the PAGE_SIZE fast path is very shape-specific, clobbers many registers (`r19`-`r25`) with manual save/restore, and correctness relies on exact pairing between fault labels and fixups.
