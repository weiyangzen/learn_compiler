# Research: sources/bpf-next/include/linux/crc4.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crc4.h`
Declares a 4-bit CRC helper over a `uint64_t` bitstream and explicit bit length. Integration is niche/protocol-specific; callers need to supply the exact bit count because the API is not byte-oriented.
