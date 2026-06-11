# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_relay.c

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_relay.c`
Purpose: implements PF↔VF relay messaging over GuC transport, including transaction tracking, request/reply marshalling, retry/busy handling, mempool-backed buffering, worker-based dispatch of inbound actions, and KUnit test hooks. Important symbols: `struct relay_transaction`, `xe_guc_relay_init()`, `xe_guc_relay_send_to_pf()/send_to_vf()`, `relay_send_message_and_wait()`, inbound handlers `xe_guc_relay_process_guc2vf()/guc2pf()`, HXG packet builders, and `relay_action_handler()` which routes PF-side requests into `xe_gt_sriov_pf_service_process_request()`. Dependencies/integration: GuC CT block send, HXG helper encoders, SR-IOV role checks, mempool/workqueue/spinlock primitives, ratelimited GT SR-IOV logging, PCI VF enumeration, and KUnit static stubs. Risks/study notes: correctness depends on matching RID/origin pairs and on proper completion wakeups for retries/busy replies; a timeout leaves the transaction unlinked with an error, so debugging relay stalls likely starts in `relay_send_message_and_wait()`. Security/tenancy boundaries are also visible: PF sanitizes relay errors sent to VFs outside debug builds.
