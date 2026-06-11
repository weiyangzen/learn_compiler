# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_4_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_4_0.h`
Purpose: VCN 4.0 interrupt source map with larger JPEG engine coverage.

Important symbols: adds `UVD_TRAP` (`114`), preserves encoder/system-message/JPEG0-style IDs, and defines `JPEG1_DECODE`, `JPEG2_DECODE`, `JPEG3_DECODE` through `JPEG7_DECODE`. Poison IDs remain `160`-`162`.

Dependencies/integration: supports more multi-JPEG hardware instances, so schedulers/IRQ handlers can route events per decode engine.

Risks/study notes: `VCN_4_0__SRCID__JPEG2_DECODE` is defined as `VCN_4_0__SRCID__JPEG_ENCODE` instead of a literal; that resolves to `151`. The alias may be intentional, but it is visually suspicious and easy to misread as a copy/paste bug. Comments indicate JRBC2 decode on the same numeric ID.
