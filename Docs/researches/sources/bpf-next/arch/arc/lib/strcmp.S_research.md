# Research: sources/bpf-next/arch/arc/lib/strcmp.S

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/lib/strcmp.S`
Purpose: older ARC700-focused `strcmp` with explicit comments about pipeline and early-termination tradeoffs. Important symbols are `ENTRY_CFI(strcmp)`, `.Lwordloop`, `.Lfound0`, and `.Lcharloop`; little-endian mode isolates the least significant differing byte via XOR/mask arithmetic, while big-endian mode compensates for false zero detection around `0x01` bytes. Dependencies are ARC integer instructions plus `linux/linkage.h`; integration role is another architecture string primitive. Risk/study note: the endian-specific zero/difference detection is subtle and performance-driven, so this file is worth comparing directly against `strcmp-archs.S` to see evolution in semantics and microarchitecture tuning.
