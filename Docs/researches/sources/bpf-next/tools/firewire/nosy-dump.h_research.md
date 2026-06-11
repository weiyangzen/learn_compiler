# Research: sources/bpf-next/tools/firewire/nosy-dump.h

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/firewire/nosy-dump.h`
- Purpose: shared wire-format and transaction-state declarations for `nosy-dump`.
- Important symbols: ACK helpers, `struct phy_packet`, `struct link_packet`, `struct subaction`, `struct link_transaction`, and `decode_fcp()` prototype.
- Dependencies/integration: consumed by both `nosy-dump.c` and `decode-fcp.c`; field bit layouts model raw snooped traffic.
- Risks/study notes: endian-sensitive bitfields and packed layouts are the main thing to scrutinize. This header is the local ABI for all decoding logic.
