# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_shared.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_shared.c`
Purpose/role: thin GEN6 shim layer that re-exports GEN4 implementations for PF/VF ops, CSR ops, device config, and VF migration ops. Important symbols: `adf_gen6_init_pf_pfvf_ops()`, `adf_gen6_init_hw_csr_ops()`, `adf_gen6_comp_dev_config()`, `adf_gen6_no_dev_config()`, `adf_gen6_init_vf_mig_ops()`.
Dependencies/integration: depends directly on GEN4 config/CSR/PFVF/VF-migration helpers and exports the wrappers with `EXPORT_SYMBOL_GPL`. Risks/study notes: GEN6 behavior here is intentionally inherited, so any GEN6-specific divergence must be handled somewhere else; this file is a good “shared-with-gen4” boundary marker.
