# Research: sources/bpf-next/include/uapi/linux/aio_abi.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/aio_abi.h`
- Purpose: Linux native AIO ABI definitions (`iocb`, `io_event`, command codes, flags).
- Important symbols/configuration: `aio_context_t`; IOCB commands (`IOCB_CMD_PREAD`, `PWRITEV`, `POLL`, etc.); flags `IOCB_FLAG_RESFD` and `IOCB_FLAG_IOPRIO`; `struct io_event`; fixed 64-byte `struct iocb` with endian-dependent ordering of `aio_key` and `aio_rw_flags`.
- Dependencies/integration: depends on `<linux/fs.h>` for `__kernel_rwf_t`; used by raw AIO syscalls and compatibility layers.
- Risks: endian-conditioned field order is easy to mishandle in userspace bindings; this is older Linux AIO, distinct from `io_uring`; reserved fields still occupy ABI space.
- Study notes: remember that the kernel writes `aio_key`; most modern code prefers `io_uring`, but this remains stable syscall ABI.
