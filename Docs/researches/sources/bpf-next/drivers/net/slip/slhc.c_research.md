# Research: sources/bpf-next/drivers/net/slip/slhc.c

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/slip/slhc.c`
- Purpose: Van Jacobson TCP/IP header compression and decompression helper used by SLIP/PPP-style low-speed serial links.
- Important symbols/configuration: Allocation/free APIs `slhc_init`/`slhc_free`, core algorithms `slhc_compress`, `slhc_uncompress`, `slhc_remember`, `slhc_toss`, internal state arrays `rstate`/`tstate`, and encode/decode helpers for compact delta representation.
- Dependencies: Under `CONFIG_INET`, depends on IPv4/TCP header structures, checksum helpers, skb-related headers, and `net/slhc_vj.h`; without `CONFIG_INET`, stub functions log and fail.
- Integration role: Pure helper module: callers maintain a `struct slcompress`, feed outgoing IP/TCP packets for compression, incoming compressed/uncompressed packets for state tracking, and consume exported symbols from other serial-link drivers.
- Risks/study notes: The code is stateful and fragile by design: receiver state can enter `SLF_TOSS` after errors and requires an explicit-index uncompressed packet to recover. Compression only applies to specific TCP ACK traffic patterns and falls back to uncompressed when options/control bits or unexpected header changes appear. Buffer-boundary checks in `decode`/`pull16` and runt/header validation in `slhc_remember`/`slhc_uncompress` are the key safety logic to study.
