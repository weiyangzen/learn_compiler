# Research: sources/bpf-next/arch/powerpc/include/asm/compat.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/compat.h`
Purpose: 32-bit compatibility ABI types and structures for powerpc kernels, especially stat and SysV IPC layouts. It also exposes compat machine strings and `is_compat_task()`.
Key symbols/config: `COMPAT_UTS_MACHINE`, `compat_stat`, `compat_ipc64_perm`, `compat_{semid,msqid,shmid}64_ds`, `compat_nlink_t`, `is_32bit_task()`.
Integration/risk/study: Layout fidelity matters for syscall ABI compatibility. The IPC structs deliberately preserve mixed-width padding expectations.
