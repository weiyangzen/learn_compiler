# Research: sources/bpf-next/arch/arc/lib/strchr-700.S

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/lib/strchr-700.S`
Purpose: ARC700-optimized `strchr` implementation with separate aligned and unaligned entry paths and endian-specific result decoding. Important symbols are `ENTRY_CFI(strchr)`, `.Laligned`, `.Loop`, `.Lfound_char`, `.Lfound0`, and the byte-detection constants built from `0x01010101` plus `norm`-based first-match location logic. It depends on ARC load/store/bit-manipulation instructions and `linux/linkage.h`; integration role is as the architecture-specific libc-style primitive used by kernel C code. Risk/study note: correctness is tightly coupled to endianness branches, alignment assumptions, and carry-tolerant byte-detection tricks; the comments explain why branch placement/alignment is itself a performance feature.
