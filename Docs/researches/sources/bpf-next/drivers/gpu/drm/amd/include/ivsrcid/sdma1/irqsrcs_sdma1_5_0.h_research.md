# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma1/irqsrcs_sdma1_5_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma1/irqsrcs_sdma1_5_0.h`
Purpose: interrupt source ID table for the SDMA1 5.0 engine. It is purely a generated-style constant map from hardware interrupt/event names to numeric source IDs.

Important symbols: `SDMA1_5_0__SRCID__*` covers atomic completion/timeouts, IB preemption, ECC, page fault/null/XNACK, trap, semaphore timeouts, SRAM ECC, preempt, VM hole, context empty, doorbell invalid, frozen, poll timeout, and SRBM write protection. Numeric values span `217` to `247` with gaps.

Dependencies/integration: consumed by AMDGPU interrupt handling and decode logic that must match ASIC interrupt cookies exactly. No code dependencies beyond inclusion; the ABI dependency is the hardware/firmware interrupt numbering.

Risks/study notes: correctness is entirely in the numeric mapping. Missing or shifted IDs would silently misclassify interrupts. The sparse numbering suggests reserved or unsupported source IDs are omitted rather than represented.
