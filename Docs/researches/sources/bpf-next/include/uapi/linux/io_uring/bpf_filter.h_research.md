# Research: sources/bpf-next/include/uapi/linux/io_uring/bpf_filter.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/io_uring/bpf_filter.h`
- Purpose: UAPI for attaching BPF filters to io_uring operations.
- Important symbols: `struct io_uring_bpf_ctx`, filter flags `IO_URING_BPF_FILTER_DENY_REST`, `...SZ_STRICT`, `struct io_uring_bpf_filter`, wrapper `struct io_uring_bpf`, command `IO_URING_BPF_CMD_FILTER`.
- Dependencies/integration: depends on `linux/types.h`; intended to be passed through `IORING_REGISTER_BPF_FILTER`-related control paths defined in `io_uring.h`.
- Risks: context PDU size is opcode-specific and version-sensitive; strict-size flag exists to prevent silent kernel/userspace disagreement. Filter bytecode is passed as raw pointer/length.
- Study notes: security/policy layer over SQE submission, not a general BPF hook API.
