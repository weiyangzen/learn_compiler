# Research: sources/bpf-next/tools/include/uapi/linux/io_uring.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/io_uring.h`
Purpose: full io_uring UAPI header defining SQE/CQE formats, setup/register/enter flags, opcode enums, mmap offsets, registration payloads, provided-buffer rings, and ancillary request structs. Important symbols are `struct io_uring_sqe`, `io_uring_cqe`, `io_uring_params`, `io_sqring_offsets`, `io_cqring_offsets`, opcode enum `io_uring_op`, registration enums, and many feature/flag bitmasks; dependencies are `linux/fs.h`, `linux/types.h`, and optionally `linux/time_types.h`. Integration role: this is the ABI contract shared with liburing and direct userspace implementations, including flexible layouts for 128-byte SQEs and 32-byte CQEs. Risks/study notes: many union fields are opcode-specific overlays, big-endian handling appears in poll fields, and correctness depends on matching the exact opcode/flag-specific interpretation of each SQE field.
