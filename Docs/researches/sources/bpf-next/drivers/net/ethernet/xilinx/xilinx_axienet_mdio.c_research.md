# Research: sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_axienet_mdio.c

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_axienet_mdio.c`
- Purpose/integration: standalone MDIO bus implementation for Axi Ethernet; `axienet_mdio_setup()` allocates/registers `mii_bus`, while read/write paths drive the MAC’s MDIO control/data registers and are consumed by the main driver’s phylink/PHY setup.
- Important symbols/config: `DEFAULT_MDIO_FREQ`, `DEFAULT_HOST_CLOCK`, `axienet_mdio_wait_until_ready()`, MDC gate helpers, and `axienet_mdio_enable()` clock-divisor programming; DT child node `mdio` can override `clock-frequency`.
- Dependencies/study notes: depends on AXI clock from the main driver, OF MDIO registration, and register helpers from `xilinx_axienet.h`; notable legacy fallback guesses host clock from `/cpu/clock-frequency` when no AXI clock is present.
- Risks: clock-divisor logic is legacy and heuristic-heavy; missing or odd clock data can still register a bus with guessed timing, and setup/teardown assumes the main driver serializes reset-vs-MDIO access with its MII lock.
