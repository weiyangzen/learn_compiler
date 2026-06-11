# Research: sources/bpf-next/arch/sparc/include/asm/bitops_32.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/bitops_32.h`
Purpose: SPARC32 atomic bit operation helpers. Important symbols: external `sp32___set_bit/clear_bit/change_bit`, inline `test_and_*` and plain mutators, generic includes for non-atomic and scan helpers. Dependencies: big-endian bit numbering assumption, `_LINUX_BITOPS_H` include discipline. Integration role: implements Linux bitops atop SPARC32 primitives. Risks/study notes: comments stress big-endian bit numbering; consumers debugging raw bitmaps must not assume little-endian layout intuition.
