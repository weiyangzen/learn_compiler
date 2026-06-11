# Research: sources/bpf-next/include/uapi/asm-generic/ioctl.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/ioctl.h`
- Purpose: generic ioctl command encoding/decoding ABI.
- Important symbols/config: defines `_IOC_*` bit widths/shifts/masks, `_IO/_IOR/_IOW/_IOWR`, size/type/dir decoders, and `IOC_*` convenience masks; `_IOC_TYPECHECK` uses `sizeof(t)` for userspace builds.
- Dependencies/integration: foundational for essentially all ioctl-number definitions.
- Risks/study notes: comment clarifies that `_IOC_WRITE` means userspace writes and kernel reads, which is easy to invert mentally.
