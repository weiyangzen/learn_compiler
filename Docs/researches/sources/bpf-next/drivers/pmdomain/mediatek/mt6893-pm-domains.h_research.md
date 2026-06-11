# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt6893-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt6893-pm-domains.h`
Purpose: MT6893 SoC-specific direct-control domain table with extensive multi-step bus protection data.

Important symbols/configuration: many local `MT6893_TOP_AXI_PROT_*` definitions plus `scpsys_domain_data_mt6893[]`; uses reused MT8192 register layout where possible. Domains span connectivity, GPU slices, ISP/VDEC/VENC/MDP/DISP/AUDIO/ADSP/CAM families.

Dependencies: `infracfg.h`, MT6893 DT power IDs, shared macros in `mtk-pm-domains.h`, and reused MT8192 protection register definitions.

Integration role: configures the common driver for a newer SoC with many staged protection handshakes.

Risks/study notes: `MT6893_POWER_DOMAIN_ADSP` is named `"audio"` in the table, producing a duplicate visible domain name with the real audio domain; that is worth studying because user-visible genpd names may collide. The file heavily mixes locally defined bits with MT8192 macros, so reuse assumptions are central to correctness.
