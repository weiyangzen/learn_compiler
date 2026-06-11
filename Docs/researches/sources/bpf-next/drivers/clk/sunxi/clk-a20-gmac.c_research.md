# Research: sources/bpf-next/drivers/clk/sunxi/clk-a20-gmac.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-a20-gmac.c`
Purpose: legacy GMAC mux+gate provider that switches between PHY TX clock and internal GMAC TX clock sources. Important symbols/config: two-parent mux table values `{0x00, 0x02}`, gate bit 2, and comments describing the MII/GMII/RGMII usage model. Dependencies/integration: intended for exclusive use by the GMAC driver, which is expected to set rate and gate state according to link mode. Risks/study notes: altering this clock outside the GMAC driver can break transmit timing because the chosen parent encodes MAC/PHY interface mode assumptions.
