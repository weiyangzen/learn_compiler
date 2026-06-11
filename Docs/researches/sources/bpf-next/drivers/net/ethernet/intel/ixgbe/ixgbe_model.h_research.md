# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_model.h

Source group: `group-002522-a61b001cc953`
Grouped report: `Docs/researches/groups/group-002522-a61b001cc953_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_model.h`
- Purpose: static tables and tiny helpers for programming flow-direct/match fields, apparently modeling packet-header offsets and next-header transitions for IPv4/TCP/UDP filters.
- Important symbols: `struct ixgbe_mat_field`, `struct ixgbe_jump_table`, `struct ixgbe_nexthdr`; field writers `ixgbe_mat_prgm_sip`, `ixgbe_mat_prgm_dip`, `ixgbe_mat_prgm_ports`; tables `ixgbe_ipv4_fields`, `ixgbe_tcp_fields`, `ixgbe_udp_fields`, `ixgbe_ipv4_jumps`; `IXGBE_MAX_HW_ENTRIES`.
- Dependencies/config: tied to `struct ixgbe_fdir_filter` and `union ixgbe_atr_input` from included driver headers; uses `__force __be32/__be16` casts to write network-order fields directly.
- Integration role: provides declarative match-programming metadata instead of open-coded header parsing logic. Other code can walk these tables to translate parsed offsets into ATR/FDIR input structures.
- Risks: tables are static data with sentinel `.val = NULL` / `.jump = NULL`; consumers must stop correctly. The forced-endian casts assume callers supply host values intended for wire-order storage.
- Study notes: this file is compact but table-driven; understand it as a schema for filter construction, not packet parsing itself.
