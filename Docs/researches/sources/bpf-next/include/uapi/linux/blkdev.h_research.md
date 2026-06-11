# Research: sources/bpf-next/include/uapi/linux/blkdev.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/blkdev.h`
Purpose: Defines block-specific `io_uring` command numbers, separate from traditional ioctl numbering.

Important symbols/configuration: `BLOCK_URING_CMD_DISCARD` using `_IO(0x12, 0)`.

Dependencies/integration: Includes ioctl/type headers. The comment ties this directly to `IORING_OP_URING_CMD`, so consumers use it in `io_uring` command submission rather than `ioctl()`.

Risks: Very small surface area, but the reuse of block major code `0x12` in a different command-number space is easy to confuse with ioctl handling if a consumer overlooks the comment.

Study notes: This header currently exports one uring command only; it is an extension point rather than a rich API.
