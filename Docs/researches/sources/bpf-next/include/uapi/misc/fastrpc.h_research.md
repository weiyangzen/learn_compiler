# Research: sources/bpf-next/include/uapi/misc/fastrpc.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/misc/fastrpc.h`
Purpose: Qualcomm FastRPC ioctl ABI for DSP process creation, invocation, DMA allocation, and memory mapping. Important symbols are the `FASTRPC_IOCTL_*` set, mapping flags enum, process-attribute enum, `FASTRPC_ATTR_SECUREMAP`, and structs for invoke arguments, init/create, mmap/unmap, mem_map/unmap, and capability query. Depends on `linux/types.h`; integration role is userspace RPC transport/control into DSP domains. Risks: many pointers are `__u64`, versioning is per-struct field rather than one global ABI version, and there is at least one typo-like field name (`vesion`) that is part of ABI.
