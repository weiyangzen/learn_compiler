# Research: sources/bpf-next/include/uapi/linux/io_uring.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/io_uring.h`
- Purpose: master UAPI for `io_uring`: SQE/CQE layouts, setup/enter/register flags, opcode registry, ring mmap offsets, registered resources, provided buffers, NAPI, restrictions, wait args, socket uring cmds, and query hooks.
- Important symbols: `struct io_uring_sqe`, `io_uring_cqe`, `io_uring_params`, ring offset structs; `enum io_uring_op`; `IOSQE_*`, `IORING_SETUP_*`, `IORING_FEAT_*`, `IORING_ENTER_*`; register op enum `io_uring_register_op`; many auxiliary structs for resources, probes, restrictions, pbuf rings, NAPI, wait, sync cancel, socket commands.
- Dependencies/integration: includes `linux/fs.h`, `linux/types.h`, `linux/time_types.h`, and nested headers `io_uring/zcrx.h`; shared with liburing and any userspace runtime directly speaking the syscall ABI.
- Risks: this is extremely layout-sensitive. `SQE128`/`CQE32`/mixed modes change structure interpretation; unions overload fields by opcode; some op flags live in nonobvious members (`poll add` flags in `len`, recv/send flags in `ioprio`). Version skew can silently break feature assumptions.
- Study notes: best studied in layers: ring memory model, SQE field multiplexing by opcode, completion semantics/flags, then registration/query subsystems.
