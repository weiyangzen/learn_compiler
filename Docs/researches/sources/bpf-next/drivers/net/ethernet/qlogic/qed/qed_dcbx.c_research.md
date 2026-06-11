# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dcbx.c

Source group: `group-002614-9a36e3410a52`
Grouped report: `Docs/researches/groups/group-002614-9a36e3410a52_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dcbx.c`
- Purpose: implements DCBX/LLDP MIB handling, negotiated protocol-to-TC mapping, PF update data preparation, and the optional `CONFIG_DCB` netlink-facing control plane for DCB/PFC/ETS/app TLVs.
- Core protocol recognition logic is table-driven: `qed_dcbx_app_update[]` maps DCBX protocol IDs to names and QED personalities; helper predicates (`qed_dcbx_*_tlv()`) classify APP TLVs by ethertype or TCP/UDP port and IEEE vs legacy encoding.
- Negotiation processing path: `qed_dcbx_mib_update_event()` reads a MIB, `qed_dcbx_process_mib_info()` parses operational APP/ETS/PFC data, updates `hw_info.num_active_tc`, `qm_info.ooo_tc`, and per-protocol results, then triggers `qed_qm_reconf()`, `qed_sp_pf_update()`, and `qed_roce_dpm_dcbx()` when operational data changes.
- Important behavior in `qed_dcbx_set_params()`: negotiated protocol state populates `struct qed_dcbx_results`, can update offload TC selection via `qed_hw_info_set_offload_tc()`, sets `dont_add_vlan0` when MF mode requires it, and programs DORQ PCP override for RoCE EDPM under UFP-specific mode.
- MIB access is mailbox/shared-memory oriented: `qed_dcbx_copy_mib()` retries until prefix/suffix sequence numbers match, avoiding torn reads. Read helpers target `public_port` offsets for operational, remote, local admin, and local/remote LLDP structures.
- Parsing helpers split common DCB data into reusable components: APP (`qed_dcbx_get_app_data()`), PFC (`qed_dcbx_get_pfc_data()`), ETS (`qed_dcbx_get_ets_data()`), then assemble local/remote/operational views returned in `struct qed_dcbx_get`.
- `CONFIG_DCB` section exposes a large dcbnl adapter. It reuses cached config (`qed_dcbx_get_config_params()`), stages overrides in `struct qed_dcbx_set`, and only commits to firmware on `setall` or explicit `hw_commit`. Many setters just update cache via `qed_dcbx_config_params(..., hw_commit = 0)`.
- Dependencies/integration: tied to MCP/public-port shared memory (`qed_mcp_cmd`, `qed_memcpy_from/to`), QM and SP subsystems, RoCE DPM code, SR-IOV/MF mode bits, and Linux DCBNL types under `CONFIG_DCB`.
- Risks: TLV interpretation mixes old and new firmware encodings, so fallback branches are important; APP priority handling uses `ffs(priority_map) - 1`, meaning only the first set bit is honored; many setters defer hardware commit, so behavior depends on later `setall`; operational updates have side effects on queue manager and firmware state.
- Study notes: follow the runtime path first (`qed_dcbx_mib_update_event()`), then the config path (`qed_dcbx_get_config_params()` / `qed_dcbx_config_params()`), then the DCBNL wrappers. The file is mostly policy/translation glue between firmware MIBs and QED internal QoS/offload state.
