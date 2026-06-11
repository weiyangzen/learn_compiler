# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/ethtool.c

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/ethtool.c`
- Purpose: ethtool implementation for the VF driver, covering link settings, stats, register dump, ring sizing, interrupt coalescing, diagnostics, WOL stubs, and driver info.
- Important symbols/config: `igbvf_gstrings_stats` maps exposed stat names to offsets inside `struct igbvf_adapter`; `igbvf_set_ringparam()` reallocates ring resources under `__IGBVF_RESETTING`; `igbvf_{get,set}_coalesce()` translate user microseconds into device ITR programming.
- Dependencies/integration role: reads device status through `er32`, calls queue/resource lifecycle helpers from `netdev.c`, and exposes VF stats that are maintained in `igbvf_update_stats()`.
- Risks/study notes: most mutating operations serialize on the adapter reset bit and may bring the interface down/up; EEPROM and pause/WOL settings are intentionally unsupported; stat export relies on raw struct offsets, so layout changes in `igbvf_adapter` matter.
