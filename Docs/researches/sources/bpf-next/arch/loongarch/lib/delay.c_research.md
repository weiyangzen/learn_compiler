# Research: sources/bpf-next/arch/loongarch/lib/delay.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/delay.c`
- Purpose: busy-wait delay primitives `__delay`, `__udelay`, and `__ndelay`.
- Important symbols/config: delays are cycle-counter based via `get_cycles()`; `__udelay` and `__ndelay` scale using `HZ` and `lpj_fine`.
- Dependencies/integration: exported for generic delay APIs on LoongArch.
- Risks/study notes: comments explicitly warn this multiplication-based scaling is only suitable for very short delays; accuracy depends on cycle counter stability and calibration.
