# Research: sources/bpf-next/arch/microblaze/include/uapi/asm/posix_types.h

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/include/uapi/asm/posix_types.h`
MicroBlaze UAPI type override for `__kernel_mode_t`, then defers to `asm-generic/posix_types.h`. Small but ABI-relevant because userspace-visible type widths must stay fixed.
