# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/papr-hvpipe.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-hvpipe.h`
Purpose: defines the header format and ioctl for `/dev/papr-hvpipe` handles. Dependencies/integration: PAPR miscdevice ABI using shared ioctl ID space; risk/study note: only two header flags are defined (`MSG_AVAILABLE`, `LOST_CONNECTION`), so consumers need to treat the payload protocol as separate.
