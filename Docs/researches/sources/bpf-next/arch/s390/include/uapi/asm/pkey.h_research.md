# Research: sources/bpf-next/arch/s390/include/uapi/asm/pkey.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/pkey.h`
Extensive pkey userspace ABI covering older CCA key ioctls and newer generic key/APQN/keyblob/protected-key workflows, plus enums for key type/size and many packed or size-constrained buffers. It is a high-risk compatibility header because it mixes legacy fixed-size blob APIs with newer pointer-and-length APIs and makes hardware/APQN matching part of the contract.
