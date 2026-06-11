# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_msg.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_msg.c`
Purpose/role: high-level VF-side messaging API: init/shutdown/restart-complete notifications, PF compatibility negotiation, and retrieval of PF-advertised capabilities and ring-to-service mapping. Important symbols: `adf_vf2pf_notify_{init,shutdown,restart_complete}()`, `adf_vf2pf_request_version()`, `adf_vf2pf_get_capabilities()`, and `adf_vf2pf_get_ring_to_svc()`.
Dependencies/integration: built on the VF protocol transport and updates fields inside `accel_dev->vf` and `hw_device`. Risks/study notes: capability parsing uses versioned fallthrough and length checks, so truncated responses degrade field-by-field; restart-complete is only sent when compat is at least `ADF_PFVF_COMPAT_FALLBACK`.
