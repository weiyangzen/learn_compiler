# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/ethtool.c

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ethtool.c`
- Purpose: Siena-specific ethtool ops table and handlers for coalescing, ring sizes, WoL, timestamp info, LEDs, register dumps, and selected PHY/FEC hooks.
- Important symbols: `efx_siena_ethtool_ops`, `EFX_ETHTOOL_EEPROM_MAGIC`, `efx_ethtool_set_coalesce()`, `efx_ethtool_set_ringparam()`, `efx_ethtool_phys_id()`.
- Dependencies: delegates most substantive work to `efx_common`, `ethtool_common`, PTP, MCDI, and type callbacks.
- Integration role: binds Linux ethtool API expectations to driver internals, especially queue reallocation and IRQ moderation policies.
- Risks: coalescing behavior preserves historical nonstandard `*_usecs_irq` compatibility; ringparam changes trigger full channel reallocation and minimum TX queue enforcement; WoL/FEC support depends entirely on backend callbacks.
- Study notes: read this with `ethtool_common.c`; this file is the concise front-end, while stats/self-test/filter/RSS details live in the common companion.
