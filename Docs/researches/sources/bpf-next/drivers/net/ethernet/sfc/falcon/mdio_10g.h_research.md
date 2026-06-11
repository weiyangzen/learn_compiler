# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/mdio_10g.h

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/mdio_10g.h`
Purpose: public header for the shared clause 45 MDIO helper layer.

Important symbols/configuration: lightweight inline wrappers `ef4_mdio_read()`, `ef4_mdio_write()`, and `ef4_mdio_read_id()` abstract the `mdio_if_info` callbacks. `ef4_mdio_phyxgxs_lane_sync()` reads PHYXS lane alignment twice before checking `MDIO_PHYXS_LNSTAT_ALIGN`. The rest of the file exposes the generic helper APIs implemented in `mdio_10g.c`, plus inline `ef4_mdio_set_flag()` over `mdio_set_flag()`.

Dependencies/integration role: includes `<linux/mdio.h>` and `efx.h`, so it sits at the boundary between Linux MDIO helpers and the driver’s `ef4_nic` abstraction. PHY-specific drivers include this file to avoid open-coding clause 45 access, reset, and AN handling.

Risks: the inline wrappers assume `efx->mdio` has been initialized correctly by PHY probe/setup. `ef4_mdio_phyxgxs_lane_sync()` intentionally discards the first read, so callers should understand it is compensating for latch/update behavior rather than doing redundant work.

Study notes: this header is thin by design; most of its value is in codifying the expected shape of `efx->mdio` and the shared helper vocabulary used by PHY drivers.
