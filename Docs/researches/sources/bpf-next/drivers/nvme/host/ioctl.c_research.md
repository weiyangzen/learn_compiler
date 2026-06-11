# Research: sources/bpf-next/drivers/nvme/host/ioctl.c

Source group: `group-002933-7944fe48cebd`
Grouped report: `Docs/researches/groups/group-002933-7944fe48cebd_research.md`

## `sources/bpf-next/drivers/nvme/host/ioctl.c`

Purpose: implements NVMe block-device, char-device, namespace-head, and `io_uring` passthrough interfaces for admin and I/O commands.

Important symbols/configuration:
- Access-control flags: `NVME_IOCTL_VEC`, `NVME_IOCTL_PARTITION`.
- `nvme_cmd_allowed` is the policy gate for unprivileged passthrough. It rejects partitions, vendor/fabrics commands, unsupported commands, intrusive command effects, and write-like operations on read-only descriptors unless `CAP_SYS_ADMIN`.
- User-request path: `nvme_alloc_user_request`, `nvme_map_user_request`, `nvme_submit_user_cmd`, `nvme_submit_io`.
- `io_uring` path: `nvme_uring_cmd_io`, `nvme_uring_cmd_end_io`, `nvme_uring_task_cb`, plus command-op dispatchers for namespace and controller devices.
- Compat support: `nvme_to_user_ptr`, `NVME_IOCTL_SUBMIT_IO32`.

Dependencies:
- NVMe core helpers from `nvme.h`, including effects-log checks and request execution.
- Block layer user-mapping APIs and integrity metadata mapping.
- `io_uring` command APIs for async passthrough.

Integration role:
- Serves classic ioctls for block and char devices: namespace-scoped I/O, controller admin commands, reset/rescan, and multiplexed multipath namespace-head ioctls.
- Reuses the same NVMe request allocation path as kernel I/O, but marks requests with `NVME_REQ_USERCMD`.
- Uses command effects (`nvme_passthru_start` / `nvme_passthru_end`) to bracket passthrough commands that may require namespace/controller side effects tracking.

Risks:
- Security correctness is concentrated in `nvme_cmd_allowed`; any mistake there expands unprivileged passthrough surface.
- Metadata and extended-LBA handling in `nvme_submit_io` is subtle; namespace format fields (`ms`, `pi_size`, `NVME_NS_EXT_LBAS`) change how user buffers are interpreted.
- `nvme_map_user_request` has a dead local `bio` variable in the error path; cleanup actually relies on `req->bio`, so this is worth checking if refactored.
- `io_uring` completion chooses inline completion only for matching poll context; cross-ring cases intentionally defer through task_work.

Study notes:
- Namespace-head ioctls drop the SRCU read lock early for controller-wide commands to avoid deletion deadlocks.
- `NVME_IOCTL_IO_CMD` on the controller char device is explicitly deprecated and only allowed when exactly one namespace exists.
