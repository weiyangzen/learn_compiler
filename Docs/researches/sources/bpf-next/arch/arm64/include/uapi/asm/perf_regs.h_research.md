# Research: sources/bpf-next/arch/arm64/include/uapi/asm/perf_regs.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/perf_regs.h`
Purpose: arm64 perf sample register enumeration.

Important symbols/configuration: enum values for `X0`..`PC`, `PERF_REG_ARM64_MAX`, and pseudo/extended `PERF_REG_ARM64_VG` with `PERF_REG_EXTENDED_MASK`.

Dependencies/integration: perf userspace decoders and kernel perf register capture must agree on numbering.

Risks/study notes: enum numbering is ABI; note the gap to `VG = 46` for extended register compatibility.
