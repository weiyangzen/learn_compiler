# Research: sources/bpf-next/arch/s390/include/uapi/asm/schid.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/schid.h`
Defines the packed/aligned `struct subchannel_id` bitfield layout. This is reused widely by channel-I/O UAPIs and by the kernel helper header, so field packing is effectively ABI.
