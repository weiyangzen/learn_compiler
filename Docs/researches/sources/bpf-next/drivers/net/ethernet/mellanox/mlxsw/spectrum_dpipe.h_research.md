# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_dpipe.h

Source group: `group-002581-e5f65bb419ce`
Grouped report: `Docs/researches/groups/group-002581-e5f65bb419ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_dpipe.h`
- Purpose: small public header for dpipe init/fini and exported table-name constants.
- Important symbols:
  - `mlxsw_sp_dpipe_init()` / `mlxsw_sp_dpipe_fini()`
  - `MLXSW_SP_DPIPE_TABLE_NAME_{ERIF,HOST4,HOST6,ADJ}`
- Integration role: lets other Spectrum code initialize dpipe support and reuse stable devlink table names.
- Risks / study notes:
  - Include guard is `_MLXSW_PIPELINE_H_`, not a file-matching name; harmless but worth noting when grepping.
  - No structure declarations here; all implementation detail remains in `spectrum_dpipe.c`.
