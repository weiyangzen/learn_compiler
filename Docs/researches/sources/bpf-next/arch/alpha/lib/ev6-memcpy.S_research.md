# Research: sources/bpf-next/arch/alpha/lib/ev6-memcpy.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/ev6-memcpy.S`
- Purpose: EV6-optimized `memcpy` for aligned and misaligned streams.
- Important symbols/config: fast path requires co-alignment; aligned large copies use an unrolled `wh64` loop; misaligned path aligns destination then assembles aligned stores from unaligned source loads.
- Dependencies/integration/risk: optimized for non-overlapping copies only; overlap is delegated to `memmove`, and the comments note important assumptions about source/destination spacing in the unrolled path.
