# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr_tcam.h

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr_tcam.h`
- Purpose: declares the TCAM multicast-router backend ops object.
- Important symbols: `extern const struct mlxsw_sp_mr_ops mlxsw_sp_mr_tcam_ops;`.
- Dependencies: Spectrum core and generic MR header.
- Integration role: tiny bridge header allowing the main driver to register the TCAM backend without exposing implementation internals.
- Risks: none in this file; all semantics live in the `.c`.
- Study notes: this header is purely for wiring.
