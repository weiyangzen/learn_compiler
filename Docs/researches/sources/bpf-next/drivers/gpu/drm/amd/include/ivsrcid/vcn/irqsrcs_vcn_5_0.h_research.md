# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_5_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_5_0.h`
Purpose: VCN 5.0 interrupt source table, extending VCN 4.0 with more JPEG decode engines.

Important symbols: same base set as VCN 4.0 plus `JPEG8_DECODE` (`177`) and `JPEG9_DECODE` (`178`). `JPEG2_DECODE` is explicitly `151` here rather than aliased.

Dependencies/integration: fits newer multimedia hardware with higher JPEG engine counts. The poison constants are retained under the `VCN_5_0__SRCID_*` namespace.

Risks/study notes: compared with VCN 4.0, the direct literal for `JPEG2_DECODE` removes one ambiguity. Consumers that size arrays by `NUM_JPEG_ENG` elsewhere need to reconcile those counts with the number of defined interrupt IDs.
