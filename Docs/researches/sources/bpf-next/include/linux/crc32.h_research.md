# Research: sources/bpf-next/include/linux/crc32.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crc32.h`
Main CRC32 family API: IEEE little-endian and big-endian CRC32, CRC32C, optimization capability flags, and Ethernet helper macros. It integrates generic callers with optional arch-accelerated backends; study the explicit non-inversion convention, endian/bit-order distinctions, and the optimization flags because protocol mismatches are easy and silent.
