# Research: sources/bpf-next/include/uapi/linux/nvme_ioctl.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/nvme_ioctl.h`
Purpose: main NVMe userspace ioctl ABI for block passthrough, admin commands, and io_uring command submission. Important structs are `nvme_user_io`, `nvme_passthru_cmd`, `nvme_passthru_cmd64`, and `nvme_uring_cmd`; key integration points are `NVME_IOCTL_*` and `NVME_URING_CMD_*`, with `<linux/types.h>` as the only direct dependency. Risks/study: there are 32-bit vs 64-bit result/layout differences, vectored I/O reuses `data_len` as `vec_cnt`, and these structs are binary ABI surfaces where field width and padding must not drift.
