# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8183-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8183-pm-domains.h`
Purpose: MT8183 direct-control domain catalog with both INFRA and SMI bus-protection backends.

Important symbols/configuration: `scpsys_bus_prot_blocks_mt8183[] = { BUS_PROT_BLOCK_INFRA, BUS_PROT_BLOCK_SMI }`; domain table includes graphics, display, camera, codec, VPU. Uses `BUS_PROT_WR`, `BUS_PROT_WR_IGN`, and SMI clamp protection entries.

Dependencies: `mt8183-power.h`, shared Mediatek PM-domain framework, SMI clamp registers/macros.

Integration role: supplies mixed access-controller choreography for display/media blocks.

Risks/study notes: multiple domains use `_IGN` variants, meaning clear-ack is intentionally ignored on some steps; that relaxes sequencing and is worth understanding when debugging suspend/resume issues. `VPU_CORE{0,1}` add `MTK_SCPD_SRAM_ISO`, making them special among the listed domains.
