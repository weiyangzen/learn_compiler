# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_node.c

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_node.c`
Purpose: core node object lifecycle, generic node state support, pending-frame handling, ELS cleanup/shutdown sequencing, and protocol-frame dispatch into node state machines.

Important symbols/configuration: `efc_node_alloc/free/find/attach`, `efc_node_post_event/transition`, `__efc_node_shutdown`, `__efc_node_wait_els_shutdown`, `__efc_node_wait_node_free`, `__efc_node_wait_ios_shutdown`, `__efc_node_common`, and receive helpers for ELS/CT/FCP. It also implements name extraction and display-name formatting.

Dependencies/integration: depends on command layer for RPI alloc/attach/free, DMA pools, xarrays on nports, and event posting from transport/ELS completion paths. This is the central object model under device/fabric/domain state machines.

Risks/study notes: two request validators, `efc_node_check_els_req()` and `efc_node_check_ns_req()`, are stubs returning `0` in the visible code; every caller currently skips real request-type validation. Shutdown handling deliberately preserves or reuses nodes for implicit/explicit LOGO cases. `efc_node_post_event()` manages recursion depth and deferred free, so it is critical for correctness.
