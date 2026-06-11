# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_devlink.h

Source group: `group-002413-745d889e93ca`
Grouped report: `Docs/researches/groups/group-002413-745d889e93ca_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_devlink.h`
- Purpose: shared devlink helper header for BNXT-specific devlink private data, NVM parameter metadata, and exported health/register APIs.
- Important symbols/configuration: `struct bnxt_dl` stores backpointer plus `remote_reset`; inline helpers `bnxt_get_bp_from_dl`, `bnxt_dl_remote_reload`, `bnxt_dl_get_remote_reset`, `bnxt_dl_set_remote_reset`; NVM offsets and bounds (`NVM_OFF_*`, `BNXT_MSIX_VEC_*`, cfg version sizes); enums for NVM directory types and version reporting types; `struct bnxt_dl_nvm_param`.
- Dependencies: expects devlink types/macros and `struct bnxt`; offset constants match firmware NVM variable layout.
- Integration role: centralizes the metadata needed by `bnxt_devlink.c` to expose persistent devlink params and remote reload bookkeeping.
- Risks: the hard-coded NVM offsets/bit widths are firmware ABI knowledge; mismatches would read or write the wrong persistent fields.
- Study notes: use this as the map for devlink parameter IDs to NVM storage locations before reading the get/set helpers in `bnxt_devlink.c`.
