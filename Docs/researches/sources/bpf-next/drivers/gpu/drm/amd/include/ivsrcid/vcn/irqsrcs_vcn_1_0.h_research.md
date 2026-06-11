# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_1_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_1_0.h`
Purpose: VCN 1.0 interrupt source IDs for encoder and system-message events.

Important symbols: `VCN_1_0__SRCID__UVD_ENC_GENERAL_PURPOSE` (`119`), `...LOW_LATENCY` (`120`), `...SYSTEM_MESSAGE_INTERRUPT` (`124`).

Dependencies/integration: VCN 1.0 retains UVD-style naming for some interrupts, so higher-level video code must bridge legacy naming with the newer VCN block.

Risks/study notes: semantic continuity with UVD is explicit. That helps compatibility, but the mixed UVD/VCN terminology can obscure which hardware block a handler actually targets.
