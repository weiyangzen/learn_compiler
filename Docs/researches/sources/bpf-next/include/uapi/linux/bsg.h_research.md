# Research: sources/bpf-next/include/uapi/linux/bsg.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/bsg.h`
Defines the block SCSI generic UAPI for both ioctl-style (`struct sg_io_v4`) and io_uring-style (`struct bsg_uring_cmd`) passthrough. Important symbols include protocol/subprotocol IDs, queue flags, the 80-byte fixed `bsg_uring_cmd` layout, and the inline helpers that pack/unpack SCSI completion metadata into CQE `res2`. Dependencies are `linux/types.h` and, in-kernel only, `build_bug.h` for the payload-size `static_assert`; integration is with SCSI, block passthrough, and `IORING_OP_URING_CMD`. Main ABI risk is strict structure sizing/alignment and correct interpretation of packed completion fields, especially when mixing old `sg_io_v4` code with newer io_uring paths.
