# Research: sources/bpf-next/include/linux/io_uring_types.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/io_uring_types.h`
- Purpose: core internal type/flag definitions for io_uring context, requests, rings, resource tables, task_work, and command plumbing.
- Important symbols/config: `enum io_uring_cmd_flags`, `REQ_F_*` bit space, `struct io_uring_task`, `struct io_rings`, `struct io_ring_ctx`, and `struct io_kiocb` are the major state carriers. Helpers `io_kiocb_to_cmd()`/`cmd_to_io_kiocb()` overlay opcode-specific private data on a fixed request object.
- Dependencies/integration/risks/study notes: depends on block, task_work, bitmap, llist, and UAPI ring definitions. Integration role is layout contract between io_uring core and feature modules like networking, poll, provided buffers, io-wq, BPF filters, and multishot completions. Risks are high: many fields are lock/context sensitive, flags mix user-visible bits with internal bits, and the large unions rely on strict struct layout discipline.
