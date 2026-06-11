## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-tphy.c`
Purpose: generic MediaTek “T-PHY” driver covering USB2, USB3, PCIe, SATA, and SGMII variants across three IP versions. It binds child PHY nodes, maps per-port banks, applies SoC/version-specific tuning, and exposes the Linux generic PHY lifecycle (`init`, `power_on`, `power_off`, `exit`, `set_mode`).

Important symbols/configuration:
- `struct mtk_phy_pdata` drives SoC quirks: `avoid_rx_sen_degradation`, `sw_pll_48m_to_26m`, `sw_efuse_supported`, slew-rate defaults, and `version`.
- `struct mtk_phy_instance` is the per-port state: bank pointers, clocks, PHY type, type-switch syscon, eFuse values, USB2 eye parameters, BC1.2 flag, and force-mode flag.
- `mtk_phy_xlate()` is the key integration point: resolves a child PHY, records requested `PHY_TYPE_*`, initializes bank layout (`phy_v1_banks_init`/`phy_v2_banks_init`), reads eFuse and DT properties, applies optional type-switching, and initializes debugfs.
- USB2 tuning centers on `hs_slew_rate_calibrate()`, `u2_phy_props_set()`, OTG mode helpers, and optional 48 MHz to 26 MHz PLL workaround for MT8195.
- USB3/PCIe/SATA use dedicated init paths: `u3_phy_instance_init()`, `pcie_phy_instance_init()`, `sata_phy_instance_init()`.

Dependencies:
- Generic PHY framework, DT child nodes with one-cell PHY specifiers, clocks (`ref`, `da_ref`), optional syscon/regmap for muxing, optional `nvmem-cells` for software eFuse override, and `phy-mtk-io.h` helpers for masked MMIO updates.
- Debugfs support is conditional on `CONFIG_DEBUG_FS`.

Integration role:
- This is the main multi-protocol MediaTek PHY provider. Consumers select a child node plus a `PHY_TYPE_*` arg; the driver then configures the same physical block for USB3/PCIe/SGMII/SATA as needed.

Risks:
- Heavy reliance on register “magic” values and timing delays; correctness is SoC-specific.
- `readl_poll_timeout()` result in slew calibration is intentionally ignored, so failed FM detection silently falls back to a default.
- DT numeric properties are accepted without visible range checking against field widths.
- Type-switch programming via syscon is write-only here; conflicts with other mux owners would be hard to diagnose.

Study notes:
- Best path to understand behavior is `probe -> xlate -> init/power_on`.
- Separate the code mentally by protocol: USB2 is the most featureful path; PCIe/SATA are mostly register recipes layered on the shared U3 banks.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-ufs.c`
Purpose: minimal MediaTek UFS MPHY driver that only manages clocks and transitions the PHY between active and deep-hibernation register states.

Important symbols/configuration:
- `struct ufs_mtk_phy` holds MMIO base, device pointer, and two required clocks: `"unipro"` and `"mp"`.
- `ufs_mtk_phy_set_active()` and `ufs_mtk_phy_set_deep_hibern()` directly toggle PLL/CDR/SQ/DIFZ control bits.
- `ufs_mtk_phy_ops` only implements `power_on` and `power_off`; there is no explicit `init` or mode-setting path.

Dependencies:
- Generic PHY framework, MMIO resource 0, bulk clocks, and `phy-mtk-io.h` bit helpers.

Integration role:
- Acts as a simple PHY provider for a UFS controller node using `of_phy_simple_xlate`; consumers get one PHY instance with fixed behavior.

Risks:
- No polling/verification after register writes, so hardware state transitions are assumed.
- Clock enablement errors are handled, but register sequencing failures would be silent.
- Driver is tightly coupled to the single compatible `"mediatek,mt8183-ufsphy"` in this visible code.

Study notes:
- The file is intentionally narrow: focus on the active/deep-hibernation bit choreography and the fact that power sequencing, not dynamic reconfiguration, is the core responsibility.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-xfi-tphy.c`
Purpose: MediaTek 10G Ethernet SerDes/XFI T-PHY driver for mt7988-class hardware. It configures one PHY for multiple Ethernet interface modes from 1G SGMII/1000Base-X up to USXGMII/10GBase-R.

Important symbols/configuration:
- `struct mtk_xfi_tphy` stores base registers, reset control, two clocks (`"topxtal"`, `"xfipll"`), and a `da_war` flag for a 10GBase-R erratum.
- `mtk_xfi_tphy_setup()` is the core routine: it derives mode classes (`is_1g`, `is_2p5g`, `is_5g`, `is_10g`), selects LynxI vs USXGMII PCS, writes PLL/RXFE/CDR/EQ/PHYA settings, applies erratum tuning, releases resets, selects Gen2 vs Gen3 PCS mode, then enables MAC clock and TX data.
- `mtk_xfi_tphy_set_mode()` accepts only `PHY_MODE_ETHERNET` plus a narrow set of `PHY_INTERFACE_MODE_*` values.
- `mtk_xfi_tphy_reset()` uses an external reset controller rather than internal reset bits.

Dependencies:
- Generic PHY framework, Ethernet PHY interface enums, MMIO resource 0, bulk clocks, reset controller, and optional DT boolean `mediatek,usxgmii-performance-errata`.

Integration role:
- Provides a reusable PHY block to MAC/PCS consumers that need to switch the SerDes between SGMII-family and USXGMII/10G modes.

Risks:
- Large portions of setup are raw magic-value writes; maintainability depends on vendor documentation not present here.
- `set_mode()` immediately performs full hardware programming; callers must already have clocks/reset sequencing aligned with this expectation.
- No readback validation of most programmed values.

Study notes:
- Treat `mtk_xfi_tphy_setup()` as the entire design: it is effectively a handwritten mode table encoded as conditional masked writes.
- The distinction between LynxI PCS for 1G/2.5G and USXGMII PCS for 5G/10G is the main architectural split.

## `sources/bpf-next/drivers/phy/mediatek/phy-mtk-xsphy.c`
Purpose: MediaTek XS-PHY driver for USB3.1 Gen2-era hardware, covering USB2 plus USB3/PCIe/SGMII type selection with lighter functionality than `phy-mtk-tphy.c`.

Important symbols/configuration:
- `struct xsphy_instance` holds per-port state: port base, single `ref_clk`, type-switch syscon, test/eFuse knobs, and USB2 eye parameters.
- `struct mtk_xsphy` holds the shared U3 global base, child PHY list, and slew-rate calibration coefficients.
- USB2 lifecycle is implemented via `u2_phy_instance_init/power_on/power_off/set_mode` plus `u2_phy_slew_rate_calibrate()`.
- `phy_parse_property()` reads DT overrides, including HQA-style eFuse tuning values.
- `phy_type_syscon_get()` and `phy_type_set()` optionally program a shared mux between USB3/PCIe/SGMII.

Dependencies:
- Generic PHY framework, DT child nodes with one-cell type arguments, single per-port `"ref"` clock, optional global MMIO region for shared U3 settings, optional syscon/regmap, and `phy-mtk-io.h`.

Integration role:
- Similar to `phy-mtk-tphy.c` but for XS-PHY hardware layout: it provides child PHYs that consumers specialize by passing `PHY_TYPE_USB2/USB3/PCIE/SGMII`.

Risks:
- Fewer safeguards than `phy-mtk-tphy.c`: no nvmem-backed eFuse flow, and property values are written directly if nonzero.
- `glb_base` is optional at probe time, but `u3_phy_props_set()` assumes it exists when USB3 eFuse properties are used.
- Only USB2 has power hooks; other modes mostly rely on one-time init/type muxing.

Study notes:
- Compare with `phy-mtk-tphy.c`: same generic PHY/provider pattern, but reduced protocol coverage and simpler bank model.
- The split between per-port `port_base` and shared `glb_base` is essential for following U3 property programming.

## `sources/bpf-next/drivers/phy/microchip/Kconfig`
Purpose: Kconfig entries for Microchip PHY drivers under `drivers/phy/microchip`.

Important symbols/configuration:
- `PHY_SPARX5_SERDES`: tristate, selects `GENERIC_PHY`, depends on Sparx5/LAN969X-related platforms, OF, and IOMEM.
- `PHY_LAN966X_SERDES`: tristate, selects `GENERIC_PHY`, depends on LAN966X SoC/PCI support, OF, and `MFD_SYSCON`.

Dependencies:
- Build-time feature gating only; no runtime code here.

Integration role:
- Controls whether the Microchip SerDes PHY providers are built and linked.

Risks:
- `PHY_LAN966X_SERDES` depends on `MFD_SYSCON`, matching its syscon-backed mux model.
- No explicit dependency on clocks/resets because those are handled by the drivers or platform support.

Study notes:
- Useful for scoping platform expectations: Sparx5 and LAN966X are treated as separate provider families.

## `sources/bpf-next/drivers/phy/microchip/Makefile`
Purpose: build wiring for the Microchip PHY directory.

Important symbols/configuration:
- `obj-$(CONFIG_PHY_SPARX5_SERDES) := sparx5_serdes.o`
- `obj-$(CONFIG_PHY_LAN966X_SERDES) := lan966x_serdes.o`

Dependencies:
- Purely tied to the Kconfig symbols above.

Integration role:
- Confirms the directory currently exposes exactly two build targets.

Risks:
- None beyond normal Kbuild symbol/file coupling.

Study notes:
- Handy for quickly identifying the primary implementation units in this subtree.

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

## `sources/bpf-next/drivers/phy/microchip/lan966x_serdes_regs.h`
Purpose: register-definition header for LAN966X SerDes/HSIO programming.

Important symbols/configuration:
- `HSIO_SD_CFG`, `HSIO_MPLL_CFG`, `HSIO_SD_STAT`, `HSIO_HW_CFG`, `HSIO_RGMII_CFG`, and `HSIO_DLL_CFG` macros define register addressing via the compact `__REG(...)` encoding.
- Each field provides `*_SET()` and `*_GET()` helpers built on `FIELD_PREP`/`FIELD_GET`.
- `enum lan966x_target` defines `TARGET_HSIO`, matching the address-calculation scheme in the C file.

Dependencies:
- `linux/bitfield.h`, `linux/types.h`, and `linux/bug.h`.

Integration role:
- Supplies the symbolic ABI between the driver and HSIO register layout. The `.c` file’s `lan_offset()`/`lan_rmw()` wrappers decode these composite macros into actual offsets.

Risks:
- The `__REG(...)` encoding is dense; misuse is easy if future maintainers do not preserve the argument order.
- No comments explain the tuple layout beyond usage patterns.

Study notes:
- Understanding `lan_offset_()` in the C file makes this header much easier to read: these macros are not plain offsets, they are structured address descriptors.

## `sources/bpf-next/drivers/phy/microchip/sparx5_serdes.c`
Purpose: full SerDes provider for Microchip Sparx5 and LAN969x switch families. It supports 6G, 10G, and 25G lanes; mode/media/speed changes; CMU configuration; and per-family IO maps.

Important symbols/configuration:
- Static preset tables (`media_presets_25g`, `mode_presets_25g`, `media_presets_10g`, `mode_presets_10g`) encode analog tuning and link-mode recipes.
- `sparx5_serdes_match_data` instances (`sparx5_desc`, `lan969x_desc`) define family-specific IO maps, target sizes, counts, and callbacks for SerDes type and CMU lookup.
- `sparx5_sd25g28_get_params()` and `sparx5_sd10g28_get_params()` translate high-level mode/media/arg choices into large parameter structs.
- `sparx5_sd25g28_apply_params()` and `sparx5_sd10g28_apply_params()` are the core hardware sequencers, writing extensive register sets and validating PLL/PMA reset state.
- `sparx5_cmu_cfg()` / `sparx5_cmu_apply_cfg()` manage CMU bring-up and lock checks.
- Runtime entry points are `sparx5_serdes_set_mode`, `set_speed`, `set_media`, `reset`, `power_on`, `power_off`, and `validate`.

Dependencies:
- Generic PHY framework, a single core clock, one large MMIO region subdivided by family-specific IO maps, and the helper/register APIs from `sparx5_serdes.h` plus its included regs header.
- DT matching selects either `"microchip,sparx5-serdes"` or `"microchip,lan9691-serdes"`.

Integration role:
- This is the central switch-SerDes provider for two related ASIC families. Consumers request PHYs by SerDes index; the driver then configures lane type, CMU source, speed/media tuning, and power state.

Risks:
- Extremely stateful and hardware-specific; many defaults are implicit in preset tables and raw constants.
- Global `const unsigned int *tsize;` is assigned at probe from match data, which is notable shared mutable global state if multiple instances/families ever coexist.
- Configuration is re-applied on speed/media/mode changes; callers must set a coherent combination or `validate()`/runtime checks may reject it.
- Reset paths reuse the same config functions with flags, so partial failures can leave hardware mid-sequence.

Study notes:
- Best reading order: probe/match-data, SerDes type classification, mode mapping (`sparx5_serdes_get_serdesmode`), then one apply path (`sd10g28` or `sd25g28`).
- The preset/params separation is key: tables encode policy, `*_apply_params()` encodes register-level execution.

## `sources/bpf-next/drivers/phy/microchip/sparx5_serdes.h`
Purpose: shared types and inline MMIO helpers for the Sparx5/LAN969x SerDes driver.

Important symbols/configuration:
- Core enums define SerDes type (`SPX5_SDT_*`), logical mode (`SPX5_SD_MODE_*`), CMU source (`SPX5_SD10G28_CMU_*`), and matched target family.
- `struct sparx5_serdes_macro` is the per-PHY runtime object storing logical index, translated hardware index, current mode, speed, media, and backpointer to private state.
- `struct sparx5_serdes_match_data` packages family-specific constants, IO maps, and small callback ops.
- Inline helpers `sdx5_addr`, `sdx5_rmw`, `sdx5_inst_rmw`, `sdx5_rmw_addr`, and `sdx5_inst_get` are the abstraction layer used throughout the implementation.

Dependencies:
- Includes `sparx5_serdes_regs.h`; relies on composite register macros with embedded target/instance metadata.

Integration role:
- This header is the internal driver framework that lets one implementation support different register banks and lane topologies with the same code paths.

Risks:
- The helper API assumes callers pass the encoded register macro pieces in the correct order; mistakes would compile cleanly but hit wrong addresses.
- `WARN_ON` guards exist for instance bounds in some helpers, but incorrect addressing is still mostly a runtime concern.

Study notes:
- This file explains the architectural style of `sparx5_serdes.c`: register macros are not plain constants, and the helper layer is what turns them into addresses and read-modify-write operations.
