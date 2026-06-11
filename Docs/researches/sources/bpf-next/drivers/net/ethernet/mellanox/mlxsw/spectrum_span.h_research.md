# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_span.h

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_span.h`
- Purpose: declares the public SPAN ABI used by other Spectrum modules.
- Important symbols: `enum mlxsw_sp_span_session_id` maps mirror sessions to `MLXSW_TRAP_ID_MIRROR_SESSION<i>` trap IDs; `struct mlxsw_sp_span_parms` is the resolved hardware programming payload; `enum mlxsw_sp_span_trigger` and `struct mlxsw_sp_span_trigger_parms` define binding semantics; `struct mlxsw_sp_span_entry` models a shared mirror agent with refcount.
- Dependencies: includes `spectrum_router.h` for `union mlxsw_sp_l3addr`; depends on `net_device`, `refcount_t`, and opaque `mlxsw_sp`/`mlxsw_sp_port`.
- Integration role: used by switchdev and trap/sampling paths to allocate mirror agents, mark analyzed ports, and enable per-port/global triggers.
- Risks: `dest_port == NULL` is overloaded to mean “valid software-only mirror”; callers must distinguish that from outright failure.
- Study notes: read this header first when navigating `spectrum_span.c`; it defines the stable concepts before ASIC-specific implementation details appear.
