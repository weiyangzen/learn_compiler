# Research: sources/bpf-next/arch/s390/include/asm/tpi.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/tpi.h`
Defines packed/aligned TPI result formats for normal I/O and adapter-I/O interruptions. It is a pure binary-layout header whose main study value is understanding how `struct subchannel_id`, ISC, type, and adapter flags are encoded.
