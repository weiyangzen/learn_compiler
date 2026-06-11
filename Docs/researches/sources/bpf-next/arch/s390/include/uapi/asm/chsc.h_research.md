# Research: sources/bpf-next/arch/s390/include/uapi/asm/chsc.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/chsc.h`
UAPI ioctl interface for `/dev/chsc`, defining async/sync request areas, response blocks, several CHSC query/request payloads, and ioctl numbers. This is a large binary command surface where `CHSC_SIZE`-fixed buffers and nested packed layout are the main ABI concerns.
