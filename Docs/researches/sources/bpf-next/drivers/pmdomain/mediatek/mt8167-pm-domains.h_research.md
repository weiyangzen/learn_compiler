# Research: sources/bpf-next/drivers/pmdomain/mediatek/mt8167-pm-domains.h

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mt8167-pm-domains.h`
Purpose: MT8167 domain definitions for the common Mediatek PM-domain driver.

Important symbols/configuration: extra status bits `MT8167_PWR_STATUS_MFG_2D` and `_MFG_ASYNC`; domain table for `mm`, `vdec`, `isp`, `mfg_async`, `mfg_2d`, `mfg`, `conn`; `ACTIVE_WAKEUP` is enabled on several user-facing blocks.

Dependencies: shared domain/bus-protection framework and `mt8167-power.h`.

Integration role: data-only description consumed during `scpsys_probe()`.

Risks/study notes: `mfg_async` lacks SRAM ack bits, unlike other GPU-related domains, so its power sequencing semantics differ. Bus protection for `conn` is more elaborate than for most entries here.
