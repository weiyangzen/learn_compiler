# Research: sources/bpf-next/arch/x86/include/uapi/asm/mce.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/mce.h`
Purpose: UAPI record format and ioctls for machine check error logs. Important symbols: `struct mce`, `MCE_GET_RECORD_LEN`, `MCE_GET_LOG_LEN`, `MCE_GETCLEAR_FLAGS`. Dependencies/integration: shared with userspace tools like `mcelog`; comments stress append-only layout discipline. Risks/study notes: field offsets are compatibility-sensitive and vendor-specific expansion is forbidden.
