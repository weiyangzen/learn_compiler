# Research: sources/bpf-next/include/uapi/linux/cciss_ioctl.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/cciss_ioctl.h`
Builds ioctl operations on top of `cciss_defs.h`. Important symbols are the ioctl magic `'B'`, adapter info structs (`cciss_pci_info_struct`, `cciss_coalint_struct`), passthrough command structs (`IOCTL_Command_struct`, `BIG_IOCTL_Command_struct`) carrying `__user` buffers, and the `CCISS_*` ioctl numbers for querying firmware/driver/device state and issuing passthrough commands. Dependencies are `linux/types.h`, `linux/ioctl.h`, and `linux/cciss_defs.h`; integration is direct userspace management of legacy Smart Array controllers. Main risks are buffer-size constraints (`MAX_KMALLOC_SIZE`, buf/malloc size relationships) and the fact that ioctl payloads embed the packed CISS structs from the previous header.
