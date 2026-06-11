# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_memac.c

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_memac.c`
mEMAC driver covering newer 1G/2.5G/10G MAC hardware. It handles register programming, phylink/PCS/SerDes integration, multicast filtering, pause/stats support, and interrupt registration through the FMan core.

Important symbols/configuration:
- `struct memac_regs` maps the full mEMAC register set, including statistics counters and interface-mode control.
- `struct memac_cfg` stages reset/pause/promiscuous/max-frame/IPG defaults.
- Private `struct fman_mac` holds PCS handles (`sgmii_pcs`, `qsgmii_pcs`, `xfi_pcs`), optional SerDes PHY, hashes, FMan revision, and feature flags like `allmulti_enabled`.
- Main flow: `memac_initialization()` -> `memac_config()` -> `memac_init()`.

Dependencies/integration:
- Uses FMan services for revision lookup, interrupt registration, and max-frame coordination.
- Integrates with phylink using `memac_mac_ops`; PCS objects are created with `lynx_pcs_create_fwnode()`.
- Uses generic PHY APIs for optional SerDes handling and exposes ethtool stats via helper callbacks.

Risks / code notes:
- `memac_enable()` and `memac_disable()` call PHY lifecycle helpers on `memac->serdes` unconditionally, but `serdes` is explicitly optional during initialization; null handling depends on external guarantees and is worth checking.
- `memac_set_allmulti(false)` clears the whole hardware hash table but does not visibly restore per-address multicast buckets from the retained software lists.
- Interface support is partly inferred from DT and optional SerDes validation; the supported-interface matrix is subtle and split across `memac_supports()`, PCS discovery, and machine-compatible quirks.
- Several SoC/errata special cases are embedded directly in init/link-up logic, especially CRC forwarding and half-duplex capability limits.

Study notes:
- Read phylink flow in `memac_select_pcs()`, `memac_prepare()`, `memac_mac_config()`, `memac_link_up()`, `memac_link_down()`.
- Filtering behavior differs from dTSEC: multicast hash only, no unicast hash support.
- Stats helpers (`memac_get_pause_stats()`, `memac_get_rmon_stats()`, `memac_get_eth_ctrl_stats()`, `memac_get_eth_mac_stats()`) show how the driver expects ethtool consumers to read 64-bit split counters safely.
