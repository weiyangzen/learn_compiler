# Research: sources/bpf-next/include/uapi/linux/ublk_cmd.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/ublk_cmd.h`
Large UAPI for the userspace block driver (`ublk`) control plane and I/O plane. Key pieces: control/io ioctls (`UBLK_U_CMD_*`, `UBLK_U_IO_*`), feature flags (`UBLK_F_*`), device states, packed control/data structs (`ublksrv_ctrl_cmd`, `ublksrv_ctrl_dev_info`, `ublksrv_io_desc`, `ublksrv_io_cmd`, `ublk_batch_io`, `ublk_params` plus nested param structs), and inline helpers for op/flag extraction and shared-memory address encoding. Dependencies are `<linux/types.h>` plus errno/ioctl context from including code; integration is tight with `io_uring` uring_cmd flows, zero-copy buffer registration, zoned block semantics, and recovery/quiesce features. Main risks are ABI complexity, flag interdependence, partial-commit semantics in batch mode, reserved-field forward compatibility, and correctness of packed bitfield/encoded-address interpretations.
