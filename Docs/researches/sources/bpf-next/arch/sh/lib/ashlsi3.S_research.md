# Research: sources/bpf-next/arch/sh/lib/ashlsi3.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/lib/ashlsi3.S`
- Purpose: variable-count 32-bit left-shift helper.
- Important symbols: `__ashlsi3`/`__ashlsi3_r0` mask count to 0..31, index a byte jump table, then execute an optimized shift sequence.
- Dependencies/integration: replaces libgcc runtime helper expected by compiler output.
- Risks/study notes: shift count modulo 32 is explicit; dispatch relies on `mova`/relative byte offsets, so code placement must preserve range.
