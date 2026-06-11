# Research: sources/bpf-next/arch/powerpc/include/asm/fprobe.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/fprobe.h`
- Purpose: PowerPC adjustment layer on top of generic `fprobe` definitions.
- Important symbols: for `CONFIG_64BIT`, it overrides `FPROBE_HEADER_MSB_PATTERN` to derive the high-bit pattern from `PAGE_OFFSET`.
- Dependencies/integration: depends entirely on `asm-generic/fprobe.h` and the generic header-mask scheme.
- Risks/study notes: tiny header, but it hard-codes address-class expectations for 64-bit kernels.
