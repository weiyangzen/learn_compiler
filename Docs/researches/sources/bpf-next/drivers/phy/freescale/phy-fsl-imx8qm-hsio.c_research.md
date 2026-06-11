# Research: sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8qm-hsio.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8qm-hsio.c`
- Purpose: PHY provider for i.MX8QM/QXP HSIO SERDES lanes, multiplexed between PCIe and SATA. It configures per-lane clocks, mode routing, resets, PLL readiness, LTSSM gating, and shared pre-configuration for multi-lane topologies.
- Important symbols/configuration: `struct imx_hsio_priv`, `struct imx_hsio_lane`, `imx_hsio_init()`, `imx_hsio_power_on/off()`, `imx_hsio_set_mode()`, `imx_hsio_set_speed()`, `imx_hsio_xlate()`. DT properties `fsl,hsio-cfg` and `fsl,refclk-pad-mode` steer muxing and pad clock direction.
- Dependencies/integration: Heavy `regmap` use over named MMIO regions (`phy`, `ctrl`, `misc`), bulk clocks per lane, generic PHY core with phandle args `[idx, phy_type, ctrl_index]`, and `dt-bindings/phy/phy-imx8-pcie.h` / `phy.h`.
- Risks/study notes: `open_cnt` serializes shared configuration, so callers on multiple lanes depend on correct balanced power transitions. Lane-to-controller mapping is SoC-specific and encoded in control/PHY offsets; wrong phandle args can silently target the wrong slice. Polling timeouts guard PM reset clear, PMA ready, and TX PLL lock.
