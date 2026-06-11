# Research: sources/bpf-next/include/uapi/asm-generic/param.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/param.h`
- Purpose: small generic system parameter ABI header.
- Important symbols/config: `__USER_HZ`, `HZ`, `EXEC_PAGESIZE`, `NOGROUP`, `MAXHOSTNAMELEN`.
- Dependencies/integration: used by low-level libc/kernel-header consumers.
- Risks/study notes: values are compatibility-oriented constants, not tunable runtime settings.
