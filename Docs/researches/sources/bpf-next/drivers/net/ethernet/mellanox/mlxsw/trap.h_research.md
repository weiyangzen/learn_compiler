# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/trap.h

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/trap.h`
- Purpose: shared trap-ID catalog for Mellanox mlxsw hardware, covering packet traps and event traps.
- Important symbols: `MLXSW_TRAP_ID_*` values enumerate hardware trap encodings, including discard reasons, protocol/control packets, ACL traps, and mirror sessions; `enum mlxsw_event_trap_id` covers asynchronous hardware/FW event IDs.
- Dependencies: none beyond standard C preprocessor usage; designed for inclusion by driver/core code and macro-generated listener tables.
- Integration role: `spectrum_trap.c` macro tables reference these numeric IDs indirectly via `MLXSW_RXL*` helpers and session ID comments in `spectrum_span.h` depend on `MLXSW_TRAP_ID_MIRROR_SESSION0..7`.
- Risks: this is ABI-like hardware numbering; accidental renumbering would break listener registration and control-plane mapping.
- Study notes: useful as a lookup table when decoding trap tables or hardware notifications; packet trap IDs and event trap IDs are separate namespaces in the same header.
