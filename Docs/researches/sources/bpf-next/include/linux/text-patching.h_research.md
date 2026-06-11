# Research: sources/bpf-next/include/linux/text-patching.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/text-patching.h`
- Purpose: generic wrapper for architecture text-patching support with a fallback byte-copy implementation.
- Important symbols: `text_poke_copy()`.
- Dependencies: architecture header `asm/text-patching.h`; fallback uses `memcpy`.
- Integration role: lets architecture code override text patching copy semantics while giving common code a default symbol if none exists.
- Risks/study notes: fallback is only a raw copy, so any arch requiring cache/TLB/instruction-synchronization semantics must override it in `asm/text-patching.h`.
