# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/devlink.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/devlink.c`
Management-plane hooks for devlink: runtime VIF enable/disable parameters, firmware flash/update entry points, stored/running/fixed info reporting, and devlink health diagnostics. It depends on `pdsc_viftype_status`, auxiliary-bus add/remove helpers, `pdsc_firmware_update`, and direct devcmd firmware-list queries. Risks/study notes: `pdsc_dl_enable_set` updates the software `enabled` bit before iterating VFs and does not roll back on mid-loop failure, so PF/VF auxiliary devices can become partially applied relative to the devlink setting.
