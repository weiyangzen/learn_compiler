# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/uvd/irqsrcs_uvd_7_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/uvd/irqsrcs_uvd_7_0.h`
Purpose: UVD 7.0 interrupt source IDs for video encode/system-message paths.

Important symbols: `UVD_7_0__SRCID__UVD_ENC_GEN_PURP` (`119`), `...LOW_LATENCY` (`120`), and `...SYSTEM_MESSAGE_INTERRUPT` (`124`).

Dependencies/integration: ties UVD interrupt cookies to encoder queue classes and the system-message channel. Likely shared with video scheduling or fence signaling logic.

Risks/study notes: comments are sparse compared with later VCN headers. The numbering overlaps later VCN constants, which reflects reused interrupt semantics after UVD/VCN transition; consumers must bind by IP version, not just raw ID.
