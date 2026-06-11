# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_2_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_2_0.h`
Purpose: VCN 2.0 interrupt table, expanding beyond encode/system-message into JPEG and poison events.

Important symbols: legacy-style encoder/system-message IDs remain (`119`, `120`, `124`), plus `JPEG_ENCODE` (`151`), `JPEG_DECODE` (`153`), and poison IDs `VCN_2_6__SRCID_UVD_POISON`/`DJPEG0_POISON`/`EJPEG0_POISON` (`160`-`162`).

Dependencies/integration: used by newer multimedia interrupt paths that must distinguish codec and JPEG engines, plus RAS/poison signaling.

Risks/study notes: a notable oddity is that a `vcn_2_0` header contains `VCN_2_6__*` poison macros. That suggests header reuse across minor revisions and weak version hygiene; consumers should verify which macros are actually valid per ASIC.
