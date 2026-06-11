# Research: sources/bpf-next/include/media/cec.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/cec.h`
Purpose: main kernel-internal CEC core ABI, covering device nodes, filehandles, transmit/receive queues, adapter ops, registration, and EDID/connector helpers. Important symbols: `struct cec_adapter`, `struct cec_adap_ops`, queue limits, inline device ref helpers, registration APIs, event queue APIs, and `cec_get_edid_spa_location`. Dependencies: broad kernel integration across device model, kthreads, timers, RC core, CEC protocol types, optional notifier/pin support, and DRM connector metadata. Risks/study notes: this header embeds concurrency rules in comments and structure layout; study locking (`devnode->lock`, `lock_fhs`, `adap->lock`), lifecycle state booleans, and config-dependent stubs carefully because many drivers will key behavior off these contracts.
