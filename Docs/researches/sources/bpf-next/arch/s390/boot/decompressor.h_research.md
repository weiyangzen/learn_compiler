# Research: sources/bpf-next/arch/s390/boot/decompressor.h

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/decompressor.h`
- Purpose: minimal interface for boot decompression helpers.
- Important symbols/config: declares `mem_safe_offset()` and `deploy_kernel()` unless `CONFIG_KERNEL_UNCOMPRESSED`.
- Dependencies: consumed by other boot code that manages placement and decompression.
- Integration/risk/study notes: simple conditional API surface keyed on compression mode.
