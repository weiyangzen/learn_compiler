# Research: sources/bpf-next/arch/hexagon/kernel/hexagon_ksyms.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/hexagon_ksyms.c`
Purpose: exports Hexagon-specific assembly/lib symbols to modules. Key items: exports uaccess helpers, VM trap wrappers, `memcpy`, `memset`, `__phys_offset`, `_dflt_cache_att`, aligned memcpy helper, software divide/mod helpers, and `csum_tcpudp_magic`. Dependencies/integration: module code can link against these non-generic arch routines. Risks/study: exported arithmetic helpers indicate toolchain-generated calls are expected in modules.
