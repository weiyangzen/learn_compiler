# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma2/irqsrcs_sdma2_5_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma2/irqsrcs_sdma2_5_0.h`
Purpose: same role as the SDMA1 header, but for the SDMA2 5.0 block.

Important symbols: `SDMA2_5_0__SRCID__*` mirrors the SDMA1 set and keeps the same numeric assignments (`217`-`247`) for the same event names.

Dependencies/integration: used anywhere the driver distinguishes interrupt source IDs by engine/version namespace. The duplicated numbering indicates the interrupt semantic space is per-engine instance, not globally unique by macro name alone.

Risks/study notes: formatting is inconsistent versus SDMA1, but semantics appear identical. Any consumer that assumes engine-specific source IDs differ numerically would be wrong; differentiation must come from the surrounding interrupt client/block context.
