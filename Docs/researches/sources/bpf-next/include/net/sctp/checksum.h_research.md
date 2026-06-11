# Research: sources/bpf-next/include/net/sctp/checksum.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/checksum.h`
- Purpose: inline SCTP checksum computation helper.
- Important symbols: `sctp_compute_cksum()`.
- Dependencies/integration: uses `struct sctphdr` from `linux/sctp.h` and `skb_crc32c()` over the packet payload; temporarily zeroes the SCTP checksum field per protocol requirements.
- Risks: directly mutates the packet header while computing, then restores it; caller must provide a valid offset into writable skb data.
- Study notes: this is a minimal but protocol-critical helper; useful when tracing checksum generation paths or checksum-disable behavior elsewhere.
