# Research: sources/bpf-next/drivers/iommu/intel/prq.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/prq.c`
Purpose: Implements Intel page request queue handling for PRI/IOPF, including queue setup, threaded IRQ consumption, page-response emission, and PRQ draining during PASID teardown.

Important symbols/configuration: `struct page_req_dsc`, `intel_iommu_enable_prq()`, `prq_event_thread()`, `intel_iommu_drain_pasid_prq()`, `intel_prq_report()`, `intel_iommu_page_response()`, and validation helpers like `is_canonical_address()`/`prq_to_iommu_prot()`.

Dependencies/integration/risks/study notes: Integrates with queued invalidation, ATS/PRI, `iopf_queue_*`, device RID lookup, and tracepoints. The drain path is especially important: it synchronizes software queue processing with hardware drain descriptors before PASID reuse. Risks are queue overflow recovery, malformed descriptor handling, and ensuring that devices are quiesced before teardown so new requests do not race with drain logic.
