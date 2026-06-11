# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_actions.h

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_actions.h`
- Purpose: minimal header exposing ACL flex-action subsystem init/fini for Spectrum.
- Important symbols: `mlxsw_sp_afa_init()` and `mlxsw_sp_afa_fini()`.
- Dependencies/integration: includes `spectrum.h`; acts as the public entry point for wiring `mlxsw_sp->afa`.
- Risks: no behavior here, but the header is part of the internal ABI between driver modules, so signature changes ripple widely.
- Study notes: useful mainly as the inclusion boundary for the implementation in `spectrum_acl_flex_actions.c`.
