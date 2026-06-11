# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ethtool.c

Source group: `group-002581-e5f65bb419ce`
Grouped report: `Docs/researches/groups/group-002581-e5f65bb419ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ethtool.c`
- Purpose: ethtool implementation for Spectrum ports plus port-type/speed translation tables for PTYS/PTYS_EXT register formats.
- Major functional areas visible here:
  - Driver/module info, module EEPROM/page access, module reset/power mode, timestamp info, and physical-ID LED control.
  - Link diagnostics via `mlxsw_sp_port_get_link_ext_state()`, translating PDDR troubleshooting opcodes to ethtool extended link states/substates.
  - Pause configuration with headroom updates and rollback (`mlxsw_sp_port_set_pauseparam()`), sharing the same headroom machinery as DCB/PFC.
  - Port statistics plumbing: string tables, raw PPCNT-group decoding, unit conversion from cells to bytes for selected TC counters, and transceiver overheat environment stats.
  - Link settings get/set via `mlxsw_sp_port_type_speed_ops`, which abstract per-generation PTYS encoding/decoding.
- Important symbols/configuration:
  - `mlxsw_sp_port_ethtool_ops` is the exported ops table.
  - `mlxsw_sp{1,2}_port_type_speed_ops` define the translation strategy for Spectrum-1 legacy PTYS and Spectrum-2 extended PTYS.
  - Large static tables map register protocol bits to ethtool link-mode bits, speeds, and lane widths.
- Dependencies:
  - Register access (`PDDR`, `PFCC`, `PPCNT`, `PTYS`, `MLCR`), environment helpers from `core_env.h`, and PTP hooks from `mlxsw_sp->ptp_ops`.
  - `spectrum_buffers.c` headroom helpers are used for PAUSE handling.
- Integration role:
  - This is the user-facing ethtool control surface for link modes, optics EEPROM/power, MAC/PHY/RMON stats, and pause settings.
  - The `port_type_speed_ops` abstraction hides generation differences from higher-level ethtool paths.
- Risks / study notes:
  - `MLXSW_SP_PORT_ETHTOOL_STATS_LEN` excludes PTP counts, and `get_sset_count()` adds them dynamically; callers must track that split.
  - `mlxsw_sp2_from_ptys_link_mode()` uses `link.mask_ethtool[1]` when populating params; because arrays vary in length, this is a hotspot worth auditing carefully.
  - Pause changes reprogram headroom before PFCC write and roll back on failure; consistency with DCB/PFC paths matters.
