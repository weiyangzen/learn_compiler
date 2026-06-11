# Research: sources/bpf-next/include/xen/interface/hvm/dm_op.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/hvm/dm_op.h`
Purpose: minimal HVM device-model operation buffer descriptor. The only visible ABI is `struct xen_dm_op_buf { GUEST_HANDLE(void) h; xen_ulong_t size; }`, plus its guest-handle typedef; integration role is passing variable-size buffers into HVM device-model operations. Risk/study note: this header has an implicit dependency on prior Xen type/macro definitions (`GUEST_HANDLE`, `xen_ulong_t`) and is therefore include-order sensitive.
