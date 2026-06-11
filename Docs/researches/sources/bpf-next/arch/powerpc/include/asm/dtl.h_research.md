# Research: sources/bpf-next/arch/powerpc/include/asm/dtl.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/dtl.h`
Purpose: dispatch trace log definitions for pseries hypervisor scheduling traces. It exposes buffer entry layout, sizes, flags, and registration APIs.
Key symbols/config: `struct dtl_entry`, `DISPATCH_LOG_BYTES`, `N_DISPATCH_LOG`, `DTL_LOG_*`, globals `dtl_cache` and `dtl_access_lock`, `register_dtl_buffer()`, `alloc_dtl_buffers()`.
Integration/risk/study: Endianness is explicit in entry fields (`__be*`). This is a hypervisor/kernel ABI surface used for performance/debug tooling.
