# Research: sources/bpf-next/drivers/net/phy/lxt.c

Source group: `group-002694-cbbe4ea8f37b`
Grouped report: `Docs/researches/groups/group-002694-cbbe4ea8f37b_research.md`

## `sources/bpf-next/drivers/net/phy/lxt.c`
- Purpose: Intel/Level One LXT PHY family driver for `LXT970`, `LXT971`, and `LXT973`, with interrupt support and an A2-specific status-read workaround.
- Important symbols/config: separate interrupt enable/status registers for 970 and 971; `lxt973a2_update_link()` works around odd-register read corruption by priming reads and retrying; `lxt973_probe()` switches the port into fixed 100/full fiber mode when `PCR_FIBER_SELECT` is set.
- Dependencies: generic phylib helpers plus direct MDIO accesses. No OF/property parsing.
- Integration role: multiple `phy_driver` entries share common patterns; `LXT973-A2` overrides `.read_status` to use the erratum-safe path, while generic `LXT973` relies on generic status handling plus custom probe/config_aneg.
- Risks: `lxt973_probe()` abuses `phydev->priv` as a boolean sentinel by storing the function pointer `lxt973_probe`; that is unconventional and fragile. `lxt973a2_read_status()` manually resolves speed/duplex/pause and has narrow retry logic.
- Study notes: the A2 erratum workaround is the main reason this file exists instead of using generic phylib behavior.
