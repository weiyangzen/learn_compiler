# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-main.c

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-main.c`
- Purpose: central driver scaffolding for allocation, default configuration, hardware/queue count setup, netdev registration, feature exposure, and module init/exit.
- Important symbols: `xgbe_alloc_pdata`, `xgbe_set_counts`, `xgbe_config_netdev`, `xgbe_deconfig_netdev`, and module entry points `xgbe_mod_init`/`xgbe_mod_exit`.
- Dependencies/config: wires together function-pointer tables from device/PHY/I2C/descriptor backends; uses `pdata->vdata` to select PHY implementation; exposes offload features based on `pdata->hw_feat`.
- Integration role: this file is the glue between bus-specific probe code (`xgbe-pci.c`, `xgbe-platform.c`) and all operational subsystems. After bus probe populates resources, `xgbe_config_netdev` finishes device initialization and registers the interface.
- Risks: initialization order matters: function pointers and hw features must exist before queue-count calculation and PHY init. Capability exposure is optimistic and assumes deeper code really supports every advertised feature on the current variant.
- Study notes: default queue counts scale with `num_online_cpus()` but are later constrained by hardware/IRQ counts; RSS is enabled by default via random key fill; PTP/debugfs registration is conditional and happens only after `register_netdev`.
