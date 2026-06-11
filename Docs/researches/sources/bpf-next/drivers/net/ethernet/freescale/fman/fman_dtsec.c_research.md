# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_dtsec.c

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_dtsec.c`
dTSEC MAC implementation for older 1G FMan MAC blocks. It programs dTSEC registers, wires the MAC into phylink/PCS, manages multicast/unicast filtering, and registers its interrupt handlers through the FMan interrupt multiplexer.

Important symbols/configuration:
- `struct dtsec_regs` is the full dTSEC MMIO layout, including MAC config, hash tables, and MIB counters.
- `struct dtsec_cfg` holds software defaults such as pause timing, IPG, preamble length, prepend bytes, and maximum frame size.
- `struct fman_mac` here is the dTSEC-private MAC object, carrying register pointer, callbacks, hashes, TBI PCS device, phylink PCS, and FMan revision.
- Main setup path: `dtsec_initialization()` -> `dtsec_config()` -> `dtsec_init()` -> `init()`.

Dependencies/integration:
- Uses FMan exports for revision lookup, interrupt registration, MAC reset, and max-frame coordination.
- Hooks into phylink via `dtsec_mac_ops` and a clause-22 PCS wrapper (`dtsec_pcs_ops`) over the TBI MDIO device.
- Uses shared hash-table helpers from `fman_mac.h`.

Risks / code notes:
- `dtsec_isr()` contains a documented TX lockup erratum workaround with `FIXME: This races with the rest of the driver!`; that path manipulates RX/TX stop and MAC reset inside interrupt context.
- `dtsec_enable()` and `dtsec_disable()` are stubs, so “enable/disable” lifecycle is mostly link-state driven rather than resource driven.
- `event_cb` is validated in `check_init_parameters()` but this file primarily routes to `exception_cb`; the event path is thin.
- Hash programming depends on `RCTRL_GHTX` state and CRC bucket computation; multicast/unicast behavior differs subtly.

Study notes:
- The phylink-facing behavior is concentrated in `dtsec_select_pcs()`, `dtsec_mac_config()`, `dtsec_link_up()`, and `dtsec_link_down()`.
- Filtering logic is split between exact station address programming (`set_mac_address()`) and hash-table bucket management (`dtsec_add_hash_mac_address()` / `dtsec_del_hash_mac_address()`).
- Initialization also configures the TBI PHY through `mdiodev_write()` to reset and clock-select the internal PCS.
