# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/papr-miscdev.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-miscdev.h`
Purpose: reserves the shared ioctl type ID (`0xb2`) for PAPR miscdevices. Dependencies/integration: included by several other UAPI headers in this subset; risk/study note: changing it would break all those ioctl encodings.
