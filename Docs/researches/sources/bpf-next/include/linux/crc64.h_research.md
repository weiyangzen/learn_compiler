# Research: sources/bpf-next/include/linux/crc64.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crc64.h`
Declares two 64-bit CRC variants: big-endian ECMA-182 and CRC64-NVME with built-in inversion semantics. This is used where stronger integrity checks are required; the important study note is that `crc64_nvme()` intentionally bakes in start/end inversion unlike the generic CRC32-style APIs.
