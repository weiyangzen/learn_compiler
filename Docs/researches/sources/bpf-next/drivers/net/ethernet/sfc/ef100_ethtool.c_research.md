# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_ethtool.c

Source group: `group-002636-797f109a21f4`
Grouped report: `Docs/researches/groups/group-002636-797f109a21f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_ethtool.c`
- Purpose: EF100-specific ethtool ops wrapper, mostly reusing common `efx_ethtool_*` helpers and overriding ring-parameter reporting.
- Important symbols/configuration: `EFX_EF100_MAX_DMAQ_SIZE` fixes max RX/TX ring exposure to `16384`; `ef100_ethtool_get_ringparam()` reports current `efx->rxq_entries`/`txq_entries`; `ef100_ethtool_ops` wires in driver info, pause/FEC/RSS/stats/reset/module EEPROM hooks.
- Dependencies: common ethtool helpers, `mcdi_port_common.h`, `mcdi_functions.h`, and shared RSS context support.
- Integration role: assigned in `ef100_register_netdev()` so userspace tooling sees EF100 capabilities through standard ethtool entrypoints.
- Risks: the file itself is thin; correctness mostly depends on the shared helpers and on `EFX_EF100_MAX_DMAQ_SIZE` matching hardware/firmware limits.
- Study notes: useful mainly to see which common ethtool features EF100 exposes and that RSS context operations are enabled per-context (`rxfh_per_ctx_key = true`).
