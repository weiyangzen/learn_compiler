# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_edif_bsg.h

Source group: `group-003259-a3ba0a3fd46c`
Grouped report: `Docs/researches/groups/group-003259-a3ba0a3fd46c_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_edif_bsg.h`
- Purpose: defines the userspace BSG/vendor command ABI for EDIF authentication, SA updates, stats, and doorbell events.
- Important symbols:
  - Versioning/constants: `EDIF_VERSION1`, `ELS_MAX_PAYLOAD`, `QL_VND_SC_*`, `VND_CMD_AUTH_STATE_*`, `QL_VND_SA_STAT_*`, `QL_VND_RX_SA_KEY`, `QL_VND_TX_SA_KEY`.
  - App identity and lifecycle: `struct app_id`, `app_start`, `app_stop`, `app_start_reply`.
  - Auth/ELS transport: `enum auth_els_sub_cmd`, `struct extra_auth_els`, `qla_bsg_auth_els_request/reply`, `auth_complete_cmd`.
  - FC info/stat queries: `app_pinfo_req`, `app_pinfo`, `app_pinfo_reply`, `app_sinfo_req`, `app_sinfo`, `app_stats_reply`.
  - SA update ABI: `struct qla_sa_update_frame` with `SAU_FLG_*` and embedded `fast_sa_index` bitfield.
  - Async event ABI: `struct edif_read_dbell`, `struct edif_app_dbell`, `struct edif_sa_update_aen`, `struct aen_complete_cmd`.
- Dependencies/configuration:
  - Uses `fc_bsg_request/reply`, `port_id_t`, packed structs, and explicit endian-sensitive `remote_pid` layout handling.
- Integration role:
  - This is the stable wire format between the kernel driver and the authentication app. `qla_edif.c` copies these structs directly to/from SG payloads.
- Risks:
  - The ABI relies on packed structs and fixed padding/reserved fields; layout changes are highly compatibility-sensitive.
  - `fast_sa_index` is a 10-bit bitfield inside a packed request, so compiler/layout assumptions matter.
  - Endianness of `remote_pid` is explicitly conditional and must stay aligned with userspace expectations.
- Study notes:
  - Map these types directly to the `switch` in `qla_edif_app_mgmt`; that gives a complete command-to-structure view.
