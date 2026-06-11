# Research: sources/bpf-next/include/linux/cciss_ioctl.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/cciss_ioctl.h`
Purpose: compat-layer ioctl structure definitions for 32-bit userspace talking to the cciss driver on compat kernels. Important symbols are `IOCTL32_Command_struct`, `BIG_IOCTL32_Command_struct`, and `CCISS_PASSTHRU32`/`CCISS_BIG_PASSTHRU32`. Dependency is the UAPI cciss ioctl header and `CONFIG_COMPAT`; integration role is binary ABI preservation. Risk/study note: the only material change is 32-bit user pointers stored as `__u32`, so copy/translation code must handle them carefully.
