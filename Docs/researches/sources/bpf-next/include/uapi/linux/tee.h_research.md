# Research: sources/bpf-next/include/uapi/linux/tee.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tee.h`
Purpose: generic userspace ABI for TEE drivers, including sessions, invocation, supplicant calls, shared memory, and object references. Important symbols: version/shared-memory/ioctl structs, param attribute type system (`VALUE`, `MEMREF`, `UBUF`, `OBJREF`, `META`), session/invoke/cancel/close/supplicant ioctls, and capability/login constants; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: common control plane used by OP-TEE and other TEE implementations while leaving command payload semantics to each protocol. Risks/study: variable-sized ioctl buffers with trailing parameter arrays require exact sizing, many fields are in/out, and shared-memory IDs/null sentinels are part of the ABI contract.
