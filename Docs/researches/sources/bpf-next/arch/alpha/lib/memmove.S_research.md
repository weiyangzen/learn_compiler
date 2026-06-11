# Research: sources/bpf-next/arch/alpha/lib/memmove.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/memmove.S`
- Purpose: overlap-safe move primitive, delegating to `memcpy` when ranges do not overlap.
- Important symbols/config: checks overlap, direction, and co-alignment; forward and backward loops separately handle aligned and misaligned copies; preserves `dest` in `$0` for return.
- Dependencies/integration/risk: depends on `memcpy` sharing GP state (`!samegp` branch comment); backward misaligned paths are byte-oriented and simpler, trading speed for correctness.
