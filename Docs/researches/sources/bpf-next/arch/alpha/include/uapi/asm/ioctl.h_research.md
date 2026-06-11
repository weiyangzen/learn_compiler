# Research: sources/bpf-next/arch/alpha/include/uapi/asm/ioctl.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/ioctl.h`
Purpose: Alpha ioctl number encoding scheme. Key symbols: `_IOC_*` bit widths/shifts, `_IO/_IOR/_IOW/_IOWR`, decode helpers. Role: userspace ABI for constructing and interpreting ioctl numbers. Risks/study: differs from the old “anything goes” Linux scheme by design, partly for OSF/1 compatibility.
