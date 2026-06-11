# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/papr-physical-attestation.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/papr-physical-attestation.h`
Purpose: defines the 4K-bounded attestation command block and ioctl for `/dev/papr-physical-attestation`. Dependencies/integration: PAPR miscdevice ABI with big-endian length/correlator fields inside the payload structure; risk/study note: max-size comment and exact buffer sizing matter because the command is passed through firmware-facing transport.
