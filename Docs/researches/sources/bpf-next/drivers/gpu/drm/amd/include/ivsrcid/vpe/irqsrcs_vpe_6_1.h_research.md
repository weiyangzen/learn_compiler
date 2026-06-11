# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vpe/irqsrcs_vpe_6_1.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vpe/irqsrcs_vpe_6_1.h`
Purpose: VPE 6.1 interrupt source ID definitions for the video processing engine.

Important symbols: `VPE_6_1_SRCID__*` enumerates atomic completion/timeout, trap, SRBM write, context empty, preempt, queue hang, poll timeout, VM hole, MMHUB NACK general/PRT, doorbell invalid, and IB preempt. Values are contiguous `0`-`12`.

Dependencies/integration: used in VPE-specific interrupt handling for command submission and memory-fault conditions.

Risks/study notes: naming drops the double-underscore convention used by many other headers (`VPE_6_1_SRCID__...` vs `FOO__SRCID__...`). That inconsistency can matter if tooling or scripts assume a common macro pattern.
