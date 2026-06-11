# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/msgbuf.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/msgbuf.h`
Purpose: defines `msqid64_ds` layout with PPC32/PPC64 time-field differences and reserved padding. Dependencies/integration: System V message queue ABI built on `ipc64_perm`; risk/study note: time-field split/high parts on 32-bit are compatibility-sensitive.
