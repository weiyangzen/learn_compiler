# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_vfr.h

Source group: `group-002415-42cc07174ba8`
Grouped report: `Docs/researches/groups/group-002415-42cc07174ba8_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_vfr.h`
- Purpose: representor-facing declarations and SR-IOV-conditional helpers.
- Important symbols: `MAX_CFA_CODE`, representor lifecycle prototypes, `bnxt_vf_rep_get_fid()` inline, `bnxt_dev_is_vf_rep()`, and devlink eswitch mode accessors.
- Configuration gates: real interfaces appear only under `CONFIG_BNXT_SRIOV`; otherwise consumers get stubs returning inert values.
- Dependencies: depends on the internal `struct bnxt_vf_rep` layout being visible through other headers because `bnxt_vf_rep_get_fid()` dereferences `netdev_priv(dev)`.
- Integration role: links SR-IOV/TC code to representor-specific functionality without forcing all callers to know representor internals.
- Risks: the inline `bnxt_vf_rep_get_fid()` assumes `dev` really is a BNXT VF representor; callers should use `bnxt_dev_is_vf_rep()` first.
- Study notes: small header, but it defines the cross-file seam between SR-IOV control, representor RX steering, and TC offload source-FID selection.
