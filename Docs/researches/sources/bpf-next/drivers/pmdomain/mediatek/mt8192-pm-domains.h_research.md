# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8192-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8192-pm-domains.h`
Purpose: MT8192 SoC domain definitions for the common direct-control path.

Important symbols/configuration: INFRA-only protection block; domains include audio/conn, GPU slices, display/media, camera/raw blocks, codecs, IPE/ISP/ISP2. Uses both normal and `_IGN` bus-protection forms.

Dependencies: `mt8192-power.h`, shared PM-domain abstractions.

Integration role: also serves as a template reused by MT6893 for similar register layouts.

Risks/study notes: `MFG0`/`MFG1` carry `DOMAIN_SUPPLY`, later MFG slices do not, indicating top-level vs subordinate GPU rail handling. Display bus-protection order is longer than most domains and likely sensitive.
