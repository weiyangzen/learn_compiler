# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_dcbnl.c

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_dcbnl.c`
- Implements DCBNL-facing Priority Flow Control support: validates PFC bitmap vs queue count, allocates per-priority TX scheduler chains, remaps SQ->SMQ bindings, pushes CGX PFC config, and updates BPIDs in RQ/Aura contexts.
- Important symbols: `otx2_pfc_txschq_alloc[_one]()`, `otx2_pfc_txschq_update()`, `otx2_config_priority_flow_ctrl()`, `otx2_update_bpid_in_rqctx()`, and `otx2_dcbnl_ops`.
- Dependencies: `CONFIG_DCB`, mailbox AQ/NIX/CGX messages, netdev queue stop/start helpers, scheduler APIs declared in `otx2_common.h`.
- Integration role: sits between Linux DCBNL and the hardware scheduler/backpressure model. It is also called indirectly by flow handling when VLAN-priority rules need per-priority BPIDs.
- Risks: `otx2_pfc_update_sq_smq_mapping()` ignores the return value of `otx2_sync_mbox_msg()`, so SQ remap failures can be silent. `queue_to_pfc_map` uses `u8` values with `0` as the implicit “unset” state, which makes priority `0` ambiguous and weakens duplicate-mapping checks.
- Study notes: the code assumes PFC priorities map directly onto queue indices; CN10K uses `nix_cn10k_aq_enq`, older parts use `nix_aq_enq`, with different SMQ mask widths.
