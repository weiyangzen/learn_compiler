# Research: sources/bpf-next/drivers/target/target_core_alua.c

Source group: `group-003356-69b828ab843c`
Grouped report: `Docs/researches/groups/group-003356-69b828ab843c_research.md`

## `sources/bpf-next/drivers/target/target_core_alua.c`
- Purpose: SPC ALUA implementation for the generic target core. It handles ALUA command emulation (`REPORT TARGET PORT GROUPS`, `SET TARGET PORT GROUPS`, `REPORT REFERRALS`), access-state checks on incoming I/O, LU/TG port group membership, LBA-dependent path maps, and persistence of ALUA metadata.
- Important symbols: `target_alua_state_check()` gates normal command execution based on current ALUA state; `core_alua_do_port_transition()` and `core_alua_do_transition_tg_pt()` perform explicit/implicit state changes and queue unit attentions; `core_alua_set_tg_pt_secondary_state()` manages secondary/offline state; `core_alua_allocate_*`/`free_*` manage LU groups, TG port groups, and referral/LBA-map objects.
- Dependencies: target-core internal structures (`se_device`, `se_lun`, `se_dev_entry`, `se_node_acl`), UA helpers (`core_scsi3_ua_allocate`), configfs naming, and metadata path root `db_root` provided by configfs code.
- Integration role: this file is the ALUA policy engine behind both command-time behavior and configfs management. `target_core_configfs.c` exposes its knobs, while normal I/O paths call `target_alua_state_check()` and related helpers to enforce access semantics.
- State behavior: optimized paths pass immediately; non-optimized paths mark `SCF_ALUA_NON_OPTIMIZED` for delayed execution; standby/unavailable/transition/LBA-dependent states selectively reject commands with target-core sense reasons; explicit STPG transitions propagate across matching TG port groups within an ALUA LU group.
- Visible risks: metadata persistence is best-effort and does not roll back actual state transitions on write failure; several destructors busy-wait on refcounts with `cpu_relax()`; `target_emulate_set_target_port_groups()` has an inline `// XXX: racy unlock` comment on the secondary-state path; LBA-dependent behavior is nontrivial and easy to misconfigure because it depends on consistent per-range per-port-group map definitions.
- Study notes: trace this in three layers: command emulation (`target_emulate_*`), runtime I/O gating (`target_alua_state_check()`), and config/runtime object management (`core_alua_allocate_*`, attach/detach helpers). The `default_lu_gp` and per-device `default_tg_pt_gp` are the baseline topology that configfs later mutates.
