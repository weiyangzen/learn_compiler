# Research: sources/bpf-next/arch/mips/include/uapi/asm/shmbuf.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/shmbuf.h`
- UAPI SysV shared-memory structure layouts for MIPS, including `shmid64_ds` and `shminfo64`.
- Important detail: 32-bit layout repurposes padding/high bits for time fields because older MIPS lacked clean 64-bit time padding.
- Risks/study notes: libc translation for time64 compatibility is explicitly called out in comments.
