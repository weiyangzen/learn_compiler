# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_msg.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_msg.c`
Purpose/role: high-level PF-side notification helpers and block-message providers for capability and ring-to-service-map queries. Important symbols: `adf_pf2vf_notify_{restarting,restarted,fatal_error}()`, `adf_pf2vf_wait_for_restarting_complete()`, `adf_pf_capabilities_msg_provider()`, and `adf_pf_ring_to_svc_msg_provider()`.
Dependencies/integration: sits above the lower PF protocol transport and below SR-IOV lifecycle code; uses `pci_num_vf()`, `adf_send_pf2vf_msg()`, and device capability fields. Risks/study notes: providers currently always build fixed message versions (`capabilities_v2`, `ring_to_svc_map_v1`) and ignore the `compat` parameter, so negotiated-version behavior is limited here.
