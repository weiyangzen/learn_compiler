# Research: sources/bpf-next/include/uapi/asm-generic/msgbuf.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/msgbuf.h`
- Purpose: generic SysV message-queue descriptor ABI.
- Important symbols/config: `struct msqid64_ds` uses `__BITS_PER_LONG` to choose 64-bit direct time fields vs split low/high fields; includes queue byte/count fields and creator/receiver PIDs.
- Dependencies/integration: relies on `ipc64_perm` and generic posix types.
- Risks/study notes: time-field splitting and endian comments are important for compat code and userspace reconstruction.
