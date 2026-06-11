# Research: sources/bpf-next/include/xen/interface/io/protocols.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/protocols.h`
Purpose: string constants naming machine-ABI protocol variants for Xen I/O interfaces. Important symbols are `XEN_IO_PROTO_ABI_*` and `XEN_IO_PROTO_ABI_NATIVE`, selected by preprocessor arch checks; integration role is XenStore/config-time agreement on request/response structure ABI, referenced by interfaces like pvUSB. Risks/study notes: unsupported architectures hard-fail compilation, and ARM/AArch64 intentionally share the single `"arm-abi"` identifier.
