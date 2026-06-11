# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_devlink.h

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_devlink.h`
- Minimal devlink header defining the version namespace enum and the alloc/free/register/unregister prototypes used by `bnge_core.c`.
- Important symbol is `enum bnge_dl_version_type`, which distinguishes fixed/running/stored version reporting in `bnge_devlink.c`.
- Integration role is straightforward interface separation for the devlink submodule.
- Study note: no private structs are exposed here, so the devlink implementation intentionally keeps its internal helpers local.
