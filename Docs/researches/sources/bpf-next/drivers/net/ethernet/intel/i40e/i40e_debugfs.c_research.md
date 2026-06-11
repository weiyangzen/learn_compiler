# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_debugfs.c

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_debugfs.c`
- Purpose: debugfs control surface for privileged runtime inspection and ad hoc operations: VSI/VEB/VF dumps, descriptor/AQ dumps, LLDP control, NVM reads, register read/write, resets, and some netdev op triggers.
- Important symbols: top-level handlers `i40e_dbg_command_write` and `i40e_dbg_netdev_ops_write`; setup/teardown `i40e_dbg_init/exit`, `i40e_dbg_pf_init/exit`; many dump helpers like `i40e_dbg_dump_vsi_seid`, `i40e_dbg_dump_desc`, `i40e_dbg_dump_aq_desc`.
- Dependencies/integration: compiled only under `CONFIG_DEBUG_FS`; depends broadly on PF/VSI/VEB/VF internals, adminq helpers, debugfs/file APIs, and some DCB/LLDP behavior under `CONFIG_I40E_DCB`.
- Risks/study notes: this is a powerful maintenance backdoor, not a stable ABI. It exposes raw register writes, arbitrary AQ commands, LLDP start/stop, and NVM reads, so misuse can perturb device state significantly. Many dumps are best-effort snapshots over live structures; concurrency protection is limited and geared toward debugging rather than strict consistency.
