# Research: sources/bpf-next/drivers/net/ethernet/freescale/gianfar_ethtool.c

Source group: `group-002457-7ce5989d73e8`
Grouped report: `Docs/researches/groups/group-002457-7ce5989d73e8_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/gianfar_ethtool.c`
Purpose: ethtool-facing control plane for Gianfar. It exposes stats, register dumps, interrupt coalescing, ring sizing, pause settings, message level, WoL, RX flow steering/classifier programming, RX hash field programming, and timestamp capabilities.

Important symbols/configuration:
- Stats/regs: `gfar_gstrings()`, `gfar_fill_stats()`, `gfar_sset_count()`, `gfar_get_regs()`.
- Coalescing/rings: `gfar_gcoalesce()`, `gfar_scoalesce()`, `gfar_gringparam()`, `gfar_sringparam()`, with bounds `GFAR_MAX_COAL_USECS`/`GFAR_MAX_COAL_FRAMES`.
- Pause/features: `gfar_gpauseparam()`, `gfar_spauseparam()`, `gfar_set_features()`, message level getters/setters.
- WoL under `CONFIG_PM`: `gfar_get_wol()`, `gfar_set_wol()`.
- RX classification/filer pipeline: `gfar_set_nfc()`, `gfar_get_nfc()`, `gfar_add_cls()`, `gfar_del_cls()`, `gfar_process_filer_changes()`, `gfar_convert_to_filer()`, `gfar_write_filer_table()`, `gfar_set_rxfh_fields()`, `gfar_ethflow_to_filer_table()`.
- Timestamp capability exposure: `gfar_get_ts_info()` using `fsl,etsec-ptp`.

Dependencies:
- Depends heavily on `gianfar.h` structures/constants and on core driver helpers such as `stop_gfar()`, `startup_gfar()`, `gfar_mac_reset()`, `gfar_write_filer()`.
- Uses Linux ethtool/PHY APIs, VLAN helpers, OF platform lookup, and QorIQ PTP support.

Integration role:
- Supplies `gfar_ethtool_ops`, which `gfar_probe()` installs into `net_device`.
- Converts user-space ethtool requests into direct hardware register updates or full device restart/rebuilds.
- Maintains a software shadow/list of RX filer rules (`priv->rx_list`) and replays them into hardware.

Risks:
- Many setters take the device through reset-sensitive paths guarded only by `GFAR_RESETTING`; concurrent operations can still be delicate.
- Filer translation is dense and mask semantics are inverted for ethtool compatibility (`gfar_invert_masks()`), which is easy to misunderstand.
- Hardware rule-table space is tight; rule insertion can fail with `-EBUSY` depending on expansion/clustering.
- `gfar_get_ts_info()` depends on a separate PTP platform device lookup rather than direct binding.

Study notes:
- For operational knobs, start with `gfar_ethtool_ops`.
- For RX classifier behavior, follow `gfar_set_nfc()` -> `gfar_add_cls()` -> `gfar_process_filer_changes()` -> `gfar_convert_to_filer()` -> `gfar_write_filer_table()`.
- Coalescing and ring changes are not just bookkeeping; they trigger MAC reset or full stop/start depending on interface state.
