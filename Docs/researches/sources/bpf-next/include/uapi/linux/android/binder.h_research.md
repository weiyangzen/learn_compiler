# Research: sources/bpf-next/include/uapi/linux/android/binder.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/android/binder.h`
- Purpose: core Android Binder IPC ABI: metadata objects, transaction wire format, driver ioctls, and command/return protocol numbers.
- Important symbols/configuration: object type tags (`BINDER_TYPE_*`), binder-sized integer typedefs gated by `BINDER_IPC_32BIT`, metadata structs (`flat_binder_object`, `binder_fd_object`, `binder_buffer_object`, `binder_fd_array_object`), transaction structs (`binder_transaction_data*`), `binder_write_read`, versioning, freeze/error/debug structs, main driver ioctls (`BINDER_WRITE_READ`, `BINDER_VERSION`, etc.), and the `BR_*`/`BC_*` protocol enums.
- Dependencies/integration: foundational ABI between Android userspace runtimes and the binder driver; `binderfs.h` and other Binder-related headers build on this.
- Risks: mixed 32/64-bit compatibility is central; pointer translation, offsets arrays, and nested buffer/fd fixups are easy to get wrong; protocol enums reuse the same numeric opcode for structurally related variants (`BR_TRANSACTION_SEC_CTX` vs `BR_TRANSACTION`).
- Study notes: separate the file into three layers: object marshaling, ioctl control plane, and stream protocol (`BC_*` commands written, `BR_*` commands read). This is a binary protocol header, not just an ioctl list.
