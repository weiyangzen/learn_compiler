# Research: sources/bpf-next/arch/s390/include/asm/os_info.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/os_info.h`
Defines the in-memory OS info block ABI used for crash/reboot tooling. `struct os_info` and `struct os_info_entry` are packed, versioned, checksummed, and indexed by constants like `OS_INFO_VMCOREINFO`, `OS_INFO_REIPL_BLOCK`, `OS_INFO_IMAGE_START`, etc.; helper APIs add data/values and expose old-kernel entries during crash dump. Integration is with lowcore `os_info`, crashkernel metadata, and dump tooling; risk is external-consumer ABI stability and checksum maintenance.
