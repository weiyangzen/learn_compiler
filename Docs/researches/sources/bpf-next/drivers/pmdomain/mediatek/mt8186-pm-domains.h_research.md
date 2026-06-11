# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8186-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8186-pm-domains.h`
Purpose: MT8186 domain descriptors with many `_IGN` bus-protection steps.

Important symbols/configuration: GPU slice domains, USB, display/image/camera/video blocks, connectivity, ADSP pieces. Caps include `KEEP_DEFAULT_OFF`, `DOMAIN_SUPPLY`, `ACTIVE_WAKEUP`, `SRAM_ISO`.

Dependencies: `mt8186-power.h` plus shared framework macros.

Integration role: drives the generic probe path for a large heterogeneous domain graph.

Risks/study notes: almost every bus-protection rule uses `BUS_PROT_WR_IGN`, so bring-up tolerates missing clear acks by design. Some domains such as `ADSP_AO` and `ADSP_INFRA` omit SRAM fields entirely, signaling simplified or always-retained control paths.
