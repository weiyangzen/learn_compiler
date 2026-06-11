# Research: sources/bpf-next/arch/parisc/lib/io.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/lib/io.c`
- Purpose: out-of-line port I/O block helpers (`ins*`/`outs*`) with explicit alignment-aware packing/unpacking for 8/16/32-bit port streams.
- Important symbols/deps: `insb/insw/insl`, `outsb/outsw/outsl`, `inb/inw/inl`, `outb/outw/outl`, `cpu_to_le16/32`, `le16_to_cpu`, `le32_to_cpu`, plus exported symbols for driver use. Risk/study notes: code is endian- and alignment-sensitive, heavily uses type-punning stores, and has special byte-shuffling paths for odd alignments; this is performance-critical and easy to regress.
