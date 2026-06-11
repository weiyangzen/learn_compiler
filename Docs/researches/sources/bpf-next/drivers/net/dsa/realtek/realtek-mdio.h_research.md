# Research: sources/bpf-next/drivers/net/dsa/realtek/realtek-mdio.h

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/realtek-mdio.h`
Purpose: transport-availability shim for MDIO-backed Realtek support.

- Important symbols: `realtek_mdio_driver_register/unregister`, `realtek_mdio_probe/remove/shutdown`.
- Configuration: when `CONFIG_NET_DSA_REALTEK_MDIO` is off, register/unregister become no-ops and probe returns `-ENOENT`.
- Integration role: allows chip/common code to reference MDIO transport helpers without local preprocessor clutter.
- Risks: none significant.
- Study notes: same pattern as the QCA LED optional wrapper, but for transport enablement.
