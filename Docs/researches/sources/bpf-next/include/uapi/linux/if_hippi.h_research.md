# Research: sources/bpf-next/include/uapi/linux/if_hippi.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_hippi.h`
Purpose: HIPPI networking header, size constants, LLC/SNAP definitions, statistics struct, and packet-header layouts.
Important symbols: `HIPPI_*` sizing constants, `hipnet_statistics`, `hippi_fp_hdr`, `hippi_le_hdr`, `hippi_snap_hdr`, and `hippi_hdr`.
Dependencies/integration: Includes byte-order/types headers; supports HIPPI packet formatting in networking code.
Risks/study notes: Several headers use endian-dependent bitfields. Comments note RFC 2067 field-order oddities in SNAP, which is a useful interoperability warning.
