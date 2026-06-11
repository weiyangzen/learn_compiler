# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/main.c

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/abm/main.c`
Purpose: Main ABM app integration for the NFP driver. It manages app initialization/cleanup, per-vNIC ABM link state, representor creation, eswitch mode transitions, qdisc/TC setup dispatch, persistent MAC assignment, and app registration.

Important symbols/configuration:
- `nfp_abm_setup_tc()` routes TC requests to ABM root qdisc, MQ, RED/GRED, or classifier-block handlers, but only for PF-port representors.
- `nfp_abm_spawn_repr()` creates PF and physical-port representors, initializes `nfp_port`, and binds `alink` as `repr->app_priv`.
- `nfp_abm_eswitch_mode_set()` flips between `DEVLINK_ESWITCH_MODE_LEGACY` and `SWITCHDEV`; switchdev enables queue management in firmware and spawns representors.
- `nfp_abm_vnic_alloc()` creates `struct nfp_abm_link`, reads firmware params, allocates `prio_map`, marks the port configured, assigns persistent/random MAC, and sets up qdisc tracking.
- `nfp_abm_fw_init_reset()` seeds all thresholds to `NFP_ABM_LVL_INFINITY`, actions to drop, and disables queue management.
- `app_abm` exports the ABM app hooks to the broader NFP app framework.

Dependencies:
- Core NFP app/pf/vnic/representor/port infrastructure.
- ABM control helpers from `ctrl.c`, classifier/qdisc helpers from other ABM files, NSP hwinfo lookup for persistent MACs.

Integration role:
- Top-level lifecycle and policy coordinator for the ABM feature set inside the larger `nfp` driver.
- Bridges devlink eswitch mode, representors, firmware ABM capability detection, and per-vNIC qdisc state.

Risks:
- Switchdev enablement is conditional on firmware RED support; otherwise `-EOPNOTSUPP`.
- Representor creation failure during switchdev transition requires cleanup of already-created representors and queue management state.
- Persistent MAC lookup is best-effort and falls back to random MAC in several failure cases.
- The code assumes ETH table count matches `max_data_vnics`; mismatch aborts app init.

Study notes:
- This file is the control-plane entrypoint; it is best read after `ctrl.c` and `cls.c`.
- The ABM app is tightly bound to the NFP app framework rather than being a standalone network driver.
