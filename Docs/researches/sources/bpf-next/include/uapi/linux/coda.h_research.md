# Research: sources/bpf-next/include/uapi/linux/coda.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/coda.h`
Purpose: large legacy UAPI for the Coda distributed filesystem, covering vnode metadata, Venus<->kernel RPC messages, downcalls, pioctl control, and mount data. Important symbols: filesystem constants (`CODA_*` opcodes, `CODA_KERNEL_VERSION`, `VC_MAXDATASIZE`), core structs (`CodaFid`, `coda_vattr`, `coda_in_hdr`, `coda_out_hdr`), the many per-op request/response structs, `union inputArgs` / `outputArgs`, `ViceIoctl`, `PioctlData`, and `coda_mount_data`. Dependencies/integration: conditionally bridges Linux and non-Linux environments, includes `linux/time.h`, and exposes flexible “placeholder” integer/pointer fields for variable data marshaling between kernel and userspace Venus. Risks/study notes: ABI is old and portability-heavy, with lots of fixed layouts, implicit payload trailing data, and mixed pointer-sized/user-pointer fields; opcode order and union layout are compatibility-critical, and some fields exist only for in-kernel use under `__KERNEL__`.
