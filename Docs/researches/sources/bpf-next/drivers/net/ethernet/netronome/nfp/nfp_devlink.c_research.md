# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_devlink.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_devlink.c`
- Purpose: devlink integration for port split/unsplit, shared-buffer pool ops, eswitch mode forwarding, firmware/hardware version reporting, flash update, and devlink-port registration.
- Important symbols/config: `nfp_devlink_ops`, `nfp_devlink_port_ops`, port lane mutation via `nfp_devlink_set_lanes()`, version export helpers for HW info and NSP version tables, and `nfp_devlink_port_register()` which populates physical port attributes including switch ID.
- Integration/risk notes: depends on `nfp_app` eswitch callbacks, NSP accessors, shared-buffer APIs, ETH table state, and devlink locking/RTNL sequencing. Risks are user-visible configuration paths: split/unsplit arithmetic, NSP access failures, and keeping ETH-table-derived metadata in sync.
