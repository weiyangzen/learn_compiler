# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/crc32.h

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/crc32.h`
- Purpose: tiny utility for POSIX CRC32. `crc32_posix_end()` extends a big-endian CRC with the encoded total length and inverts the result; `crc32_posix()` is the one-shot wrapper.
- Integration/risk/study notes: comments in `nfp.h` show resource keys are POSIX CRC32 of 8-byte strings, so this helper likely underpins firmware resource lookup logic elsewhere. The important detail is that this is not plain `crc32_be(data)`; the length post-processing matters.
