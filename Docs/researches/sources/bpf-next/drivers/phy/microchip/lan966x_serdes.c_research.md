# Research: sources/bpf-next/drivers/phy/microchip/lan966x_serdes.c

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/microchip/lan966x_serdes.c`
Purpose: LAN966X SerDes provider focused on Ethernet muxing/setup across CU, SERDES6G, and RGMII blocks. It maps a `(port, serdes index)` request to a PHY instance and programs HSIO mux and lane settings for GMII/SGMII/QSGMII/RGMII.

Important symbols/configuration:
- `struct serdes_mux` plus the large `lan966x_serdes_muxes[]` table encode valid `(idx, port, mode, submode) -> HSIO mux bits` combinations.
- `struct serdes_ctrl` owns mapped registers, device pointer, created PHYs, and the detected reference-clock flavor (`ref125`).
- `struct serdes_macro` is per-PHY runtime state: mux index, assigned port, current speed, and chosen interface mode.
- `lan966x_sd6g40_*` functions derive and apply 6G SerDes lane settings for SGMII/QSGMII, including power-up sequencing and state checks via `HSIO_SD_STAT`.
- `lan966x_rgmii_setup()` configures clocking and TX/RX delay DLL behavior for RGMII variants.
- `serdes_set_mode()` is the central operation: normalize submodes, find a matching table entry, update `HSIO_HW_CFG`, and dispatch to SGMII/QSGMII or RGMII setup as needed.

Dependencies:
- Generic PHY framework, DT binding constants from `phy-lan966x-serdes.h`, register macros from `lan966x_serdes_regs.h`, and two MMIO resources in probe: HSIO regs and hardware-status block.

Integration role:
- Exposes multiple PHY handles backed by one controller. Consumers use phandle args `(port, idx)`; the provider then binds the logical port to a SerDes macro and programs the SoC-wide mux accordingly.

Risks:
- Port-to-mux legality is hardcoded in `lan966x_serdes_muxes[]`; unsupported combinations fail with `-EINVAL`.
- `serdes_simple_xlate()` mutates `macro->port` on lookup, so consumer binding order matters if multiple clients attempted conflicting uses.
- Several setup flows rely on exact delays and state bits; sequencing bugs would surface as runtime `-EIO`.

Study notes:
- Read this file as two layers: a routing table (`lan966x_serdes_muxes[]`) and hardware sequencers (`lan966x_sd6g40_reg_cfg`, `lan966x_rgmii_setup`).
- The probe-time `ref125` detection influences PLL multiplier/rate selection later.
