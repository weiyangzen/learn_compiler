# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_isr.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_isr.c`
Purpose/role: MSI-X allocation/request/free, bank/AE interrupt handlers, VF2PF/PM/RAS interrupt dispatch, tasklet setup, and a global misc workqueue used by other subsystems. Important symbols: `adf_isr_resource_alloc/free()`, `adf_msix_isr_bundle()`, `adf_msix_isr_ae()`, `adf_handle_vf2pf_int()`, `adf_handle_pm_int()`, `adf_handle_ras_int()`, and `adf_misc_wq_*()`.
Dependencies/integration: ties PCI IRQ vectors to transport banks and AE-cluster handling; calls into PFVF ops, PM hooks, RAS ops, response tasklets, and provides the shared workqueue later used by telemetry/timer code. Risks/study notes: interrupt handling order on the AE vector is VF2PF first, then PM, then RAS; SR-IOV changes how many MSI-X vectors are allocated/requested, and there is no alternative interrupt mode fallback here.
