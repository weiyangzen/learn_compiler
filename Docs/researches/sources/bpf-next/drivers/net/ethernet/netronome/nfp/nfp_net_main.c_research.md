# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_main.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_main.c`
- Purpose: PF-side driver orchestration. It maps firmware symbols/BARs, validates firmware ABI and stride, allocates vNIC objects, allocates/distributes MSI-X, initializes the app/control-vNIC, registers devlink/debugfs/shared-buffer state, starts/stops the app, and refreshes external port tables.
- Integration/risk/study notes: this is the central bring-up/teardown path tying together `nfp_app`, port/devlink registration, symbol-table access, shared buffer registration, and queue/control BAR mappings. Risks are resource-ordering and lifetime bugs across probe/remove, workqueue-driven port refresh, and firmware-version gating; the file is the best study entry for ownership and initialization order.
