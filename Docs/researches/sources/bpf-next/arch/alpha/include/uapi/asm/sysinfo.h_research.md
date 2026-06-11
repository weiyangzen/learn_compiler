# Research: sources/bpf-next/arch/alpha/include/uapi/asm/sysinfo.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/sysinfo.h`
- Purpose: defines Alpha/OSF-style `getsysinfo`/`setsysinfo` selectors and unaligned-access control (`UAC_*`) bits.
- Dependencies/integration/risk/study notes: pure numeric ABI surface. Study note: the file documents which OSF/1 sysinfo subset Linux Alpha chose to preserve.
