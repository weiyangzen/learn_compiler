# Research: sources/bpf-next/arch/arm/kernel/head-inflate-data.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/head-inflate-data.c`
Purpose: early XIP `.data` decompressor used before normal kernel services exist. Important symbols/config: `__inflate_kernel_data()`, stack-allocated `z_stream_s` and `inflate_state`, gzip header check, and direct use of bundled zlib internals. Dependencies/integration: called from `head-common.S` when `CONFIG_XIP_DEFLATED_DATA` is enabled. Risks/study: cannot touch global state or allocate memory; direct inclusion of internal zlib headers is intentional and tightly scoped.
