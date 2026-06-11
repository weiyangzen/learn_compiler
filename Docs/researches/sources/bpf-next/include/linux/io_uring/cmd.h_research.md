# Research: sources/bpf-next/include/linux/io_uring/cmd.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/io_uring/cmd.h`
- Purpose: kernel-side API for `IORING_OP_URING_CMD` style driver commands.
- Important symbols/config: `struct io_uring_cmd` carries the file, SQE pointer, opcode/flags, and a 32-byte inline `pdu`; `IORING_URING_CMD_CANCELABLE` and `_REISSUE` reserve top SQE flag bits for kernel use; `io_uring_sqe_cmd()`/`_sqe128_cmd()` and `io_uring_cmd_to_pdu()` enforce size/layout at compile time; completion/import helpers are declared under `CONFIG_IO_URING`.
- Dependencies/integration/risks/study notes: depends on UAPI SQE layout, internal io_uring types, and blk-mq/request interfaces. Integration role is driver extensibility with async completion, deferred task_work execution, fixed-buffer import, and multishot CQEs. Risks: callers must propagate core-provided `issue_flags` instead of inventing values, respect pdu size limits, and handle !`CONFIG_IO_URING` returning `-EOPNOTSUPP`.
