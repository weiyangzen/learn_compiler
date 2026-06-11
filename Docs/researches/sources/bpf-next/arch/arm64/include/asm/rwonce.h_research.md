# Research: sources/bpf-next/arch/arm64/include/asm/rwonce.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/rwonce.h`
Purpose: LTO-specific override of `READ_ONCE()` to preserve dependency ordering using RCpc acquire loads. It uses `ALTERNATIVE` to prefer `ldapr*` over `ldar*` when `ARM64_HAS_LDAPR`, handles 1/2/4/8-byte cases in asm, and falls back to volatile loads for others. Risk: only active for `CONFIG_LTO` non-assembler non-vDSO builds, so memory-order behavior differs materially across build modes.
