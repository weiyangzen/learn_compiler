# Research: sources/bpf-next/drivers/net/ethernet/sfc/ethtool.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ethtool.c`
- Purpose: ethtool operations for registers, IRQ coalescing, ring sizing, WoL, FEC stats, timestamps, RSS/filter ops, module EEPROM access, and other standard netdev tuning/reporting.
- Key symbols: `efx_ethtool_get/set_coalesce()` bridge ethtool settings to `efx_init_irq_moderation()`; `efx_ethtool_get/set_ringparam()` expose queue depths and trigger `efx_realloc_channels()`; `efx_ethtool_phys_id()` controls LED identification; `efx_ethtool_ops` is the full ops table.
- Dependencies: uses common driver helpers, ring/channel logic, selftest/filter support, and per-NIC callback hooks.
- Integration role: attached in `efx_register_netdev()` and forms the main runtime tuning interface for admins.
- Risks: coalescing semantics deliberately reinterpret some legacy ethtool fields for compatibility; ring resizing can trigger full channel reallocation and datapath restart; TX queue minimum is silently raised to `EFX_TXQ_MIN_ENT(efx)`.
- Study notes: this file is a good map of which controls are purely generic versus delegated to NIC-type callbacks.
