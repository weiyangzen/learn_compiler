## `sources/bpf-next/include/dt-bindings/memory/tegra234-mc.h`
Purpose: DT binding constants for Tegra234 memory-controller clients, stream IDs, and interconnect dummy IDs. Important symbols: `TEGRA234_SID_*` split across ISO/NISO0/NISO1/shared domains, very large `TEGRA234_MEMORY_CLIENT_*` numeric map, and `TEGRA_ICC_MC_CPU_CLUSTER*` dummy ICC IDs. Dependencies/integration: consumed by Tegra DTs and MC/SMMU/interconnect drivers that need stable numeric IDs; the same small SID values intentionally recur across different SID domains, so the domain context matters. Risks/study notes: this is ABI-like data, so renumbering is breaking; there are naming oddities worth double-checking in consumers, e.g. `TEGRA234_MEMORY_CLIENT_SUE1WR` and comments like “FLACON”, which may indicate historical typos preserved for compatibility.

## `sources/bpf-next/include/dt-bindings/memory/tegra30-mc.h`
Purpose: Tegra30 DT constants for memory-controller software groups, reset lines, and MC client IDs. Important symbols: `TEGRA_SWGROUP_*`, `TEGRA30_MC_RESET_*`, and `TEGRA30_MC_*` client enumerations. Dependencies/integration: used by Tegra30 DT nodes and memory-controller code that configures carveouts, resets, or access groups. Risks/study notes: numbering is dense and positional, so mistakes are easy to make when matching TRM tables; there is no type structure, only raw integer contracts.

## `sources/bpf-next/include/dt-bindings/mfd/arizona.h`
Purpose: binding constants for Cirrus/Wolfson Arizona MFD devices, mostly GPIO muxing and audio-related configuration. Important symbols: `ARIZONA_GP_FN_*` function IDs, `ARIZONA_GPN_*` GPIO config bits, shortcut configs like `ARIZONA_GP_INPUT`, plus mic detect, accessory detect, and bias/input mode enums. Dependencies/integration: shared by DTS for codec/MFD nodes and Arizona drivers that parse GPIO, mic, and clocking properties. Risks/study notes: several values are bitfields meant to be ORed with function IDs, so consumers must distinguish pure enums from composable masks.

## `sources/bpf-next/include/dt-bindings/mfd/as3722.h`
Purpose: DT macros for the AMS AS3722 PMIC. Important symbols: external control pin selectors `AS3722_EXT_CONTROL_PIN_*` and interrupt numbers `AS3722_IRQ_*`. Dependencies/integration: used by PMIC DT descriptions and interrupt-controller/regulator glue that maps PMIC events to Linux IRQ indices. Risks/study notes: IRQ numbers are positional ABI for the driver’s irqdomain mapping; this file is intentionally minimal and does not define bit masks.

## `sources/bpf-next/include/dt-bindings/mfd/at91-usart.h`
Purpose: mode selection constants for AT91 USART DT bindings. Important symbols: `AT91_USART_MODE_SERIAL` and `AT91_USART_MODE_SPI`. Dependencies/integration: lets a single IP block be described in DT as either serial or SPI mode. Risks/study notes: tiny surface area, but wrong mode value changes the entire functional personality of the block.

## `sources/bpf-next/include/dt-bindings/mfd/atmel-flexcom.h`
Purpose: DT mode constants for Atmel Flexcom multi-function controllers. Important symbols: `ATMEL_FLEXCOM_MODE_USART`, `..._SPI`, `..._TWI`. Dependencies/integration: used by DT to select which child/driver personality a Flexcom instance exposes. Risks/study notes: values are small but semantically exclusive; mismatches will route the IP to the wrong subsystem.

## `sources/bpf-next/include/dt-bindings/mfd/cros_ec.h`
Purpose: typed PWM channel identifiers for Chromium OS EC bindings. Important symbols: `CROS_EC_PWM_DT_KB_LIGHT`, `...DISPLAY_LIGHT`, and `...COUNT`. Dependencies/integration: lets DT refer to logical EC-managed PWM channels instead of board-specific raw numbering. Risks/study notes: channel count is explicit, so new logical classes require coordinated header and driver updates.

## `sources/bpf-next/include/dt-bindings/mfd/dbx500-prcmu.h`
Purpose: clock ID namespace for ST-Ericsson DBx500 PRCMU bindings. Important symbols: many `PRCMU_*` clock IDs, alias IDs for DBx540-only clocks, and summary counts `PRCMU_NUM_REG_CLOCKS` / `PRCMU_NUM_CLKS`. Dependencies/integration: consumed by DT clock specifiers and PRCMU clock drivers. Risks/study notes: several names intentionally alias the same numeric ID for SoC variants (`SVAMMCSPCLK`/`SDMMCHCLK`, `SLIMCLK`/`CAMCLK`), so code must not assume one-to-one name/value mapping.

## `sources/bpf-next/include/dt-bindings/mfd/max77620.h`
Purpose: MAX77620 PMIC DT constants for IRQs and Flexible Power Sequencer settings. Important symbols: `MAX77620_IRQ_*`, FPS event sources `MAX77620_FPS_EVENT_SRC_*`, inactive states, and source selectors `MAX77620_FPS_SRC_*`. Dependencies/integration: used by regulator/PMIC DT data to describe power-event wiring and sequencing. Risks/study notes: the file mixes unrelated namespaces under one header; consumers need to know which properties expect IRQ indices versus FPS configuration enums.

## `sources/bpf-next/include/dt-bindings/mfd/palmas.h`
Purpose: external control pin constants for Palmas-family PMIC bindings. Important symbols: `PALMAS_EXT_CONTROL_PIN_ENABLE1`, `...ENABLE2`, `...NSLEEP`. Dependencies/integration: used by regulator DT properties that bind rails to external control pins. Risks/study notes: small header, but numeric meanings are board-visible electrical contracts.

## `sources/bpf-next/include/dt-bindings/mfd/qcom-rpm.h`
Purpose: Qualcomm RPM resource IDs and regulator force-mode enums. Important symbols: the large `QCOM_RPM_*` resource table for clocks, fabrics, regulators, switches, and corners, plus `QCOM_RPM_FORCE_MODE_*`. Dependencies/integration: used by DT and RPM/RPM-regulator drivers to address firmware-managed resources. Risks/study notes: resource IDs are firmware ABI, not driver-local enums; mixing resource IDs with force-mode values would be an easy integration bug because both are raw integers.

## `sources/bpf-next/include/dt-bindings/mfd/st,stpmic1.h`
Purpose: STPMIC1 PMIC DT constants for interrupt numbering and buck modes. Important symbols: `IT_*` IRQ indices and `STPMIC1_BUCK_MODE_NORMAL` / `...LP`. Dependencies/integration: used by ST PMIC driver bindings and irqdomain/regulator configuration. Risks/study notes: interrupt numbering is split into several contiguous semantic groups, but the header does not encode grouping structurally.

## `sources/bpf-next/include/dt-bindings/mfd/st-lpc.h`
Purpose: shared DT/driver mode constants for ST LPC. Important symbols: `ST_LPC_MODE_RTC`, `...WDT`, `...CLKSRC`. Dependencies/integration: selects whether the LPC block is used as RTC, watchdog, or clock source. Risks/study notes: single-field mode selection with mutually exclusive meanings; wrong value changes subsystem ownership.

## `sources/bpf-next/include/dt-bindings/mfd/stm32f4-rcc.h`
Purpose: reset/clock specifier encoding for STM32F4 RCC. Important symbols: per-bus bit numbers `STM32F4_RCC_*` and helper macros `STM32F4_*_RESET(bit)` / `..._CLOCK(bit)` that convert symbolic names into linear IDs. Dependencies/integration: consumed by DT clock/reset cells and STM32 RCC drivers. Risks/study notes: helper macros encode register-bank offsets into the integer ID space, so consumers must use the macro families, not hardcode raw values.

## `sources/bpf-next/include/dt-bindings/mfd/stm32f7-rcc.h`
Purpose: reset/clock ID encoding for STM32F7 RCC, following the STM32F4 pattern with F7-specific buses and peripherals. Important symbols: `STM32F7_RCC_*` bus bit definitions and `STM32F7_*_RESET/CLOCK` helpers. Dependencies/integration: used by DT reset/clock consumers and the RCC provider driver. Risks/study notes: there is a visible typo, `STM32FF_RCC_AHB1_ETHMACPTP`, which means `STM32F7_AHB1_CLOCK(ETHMACPTP)` would not expand to a defined symbol; that is an actual integration hazard.

## `sources/bpf-next/include/dt-bindings/mfd/stm32h7-rcc.h`
Purpose: reset-line ID encoding for STM32H7 RCC. Important symbols: `STM32H7_RCC_*` bit positions across AHB/APB banks and `STM32H7_*_RESET(bit)` helpers; unlike F4/F7, this header only defines reset helpers, not separate clock helpers. Dependencies/integration: used by DT reset specifiers for H7 peripherals. Risks/study notes: the ID space is derived from register offsets like `0x7C * 8`, so it is tightly coupled to hardware register layout.

## `sources/bpf-next/include/dt-bindings/mips/lantiq_rcu_gphy.h`
Purpose: mode selectors for Lantiq RCU-controlled GPHYs. Important symbols: `GPHY_MODE_GE` and `GPHY_MODE_FE`. Dependencies/integration: used by DT to choose gigabit vs fast-ethernet PHY operating mode. Risks/study notes: minimal header; semantic correctness depends entirely on the attached PHY/IP capabilities.

## `sources/bpf-next/include/dt-bindings/mux/mux.h`
Purpose: common idle-state constants for multiplexer bindings. Important symbols: `MUX_IDLE_AS_IS` and `MUX_IDLE_DISCONNECT`, both negative sentinel values. Dependencies/integration: shared by generic mux controller DT bindings where idle behavior is configurable. Risks/study notes: negative constants are deliberate sentinels, so consumers must treat them as special states rather than channel indices.

## `sources/bpf-next/include/dt-bindings/net/microchip-lan78xx.h`
Purpose: LED mode constants for LAN7800/LAN7850 embedded PHYs. Important symbols: `LAN78XX_*` modes covering speed/link/activity, collision, autoneg fault, and forced on/off. Dependencies/integration: used by PHY/USB NIC DT nodes to configure embedded LED behavior. Risks/study notes: numbering is sparse, with intentionally unused values; do not assume contiguous modes.

## `sources/bpf-next/include/dt-bindings/net/mscc-phy-vsc8531.h`
Purpose: LED mode constants for Microsemi/Microchip VSC8531-class PHYs. Important symbols: `VSC8531_*` LED modes plus VSC8584-specific additions such as `VSC8584_LINK_100FX_1000X_ACTIVITY`. Dependencies/integration: used by PHY DT bindings to map LED functions to the device’s hardware encodings. Risks/study notes: the header mixes VSC8531 and VSC8584 namespaces because they share most encodings; consumers must know which device-specific modes are actually supported.

## `sources/bpf-next/include/dt-bindings/net/pcs-rzn1-miic.h`
Purpose: port-selection constants for the RZN1 MIIC internal connection matrix. Important symbols: `MIIC_*_PORT` values for GMAC, RTOS, SERCOS, EtherCAT, switch, and HSR ports. Dependencies/integration: used by DT to describe internal Ethernet port routing options. Risks/study notes: the comment explicitly says valid combinations come from the datasheet; this header only names endpoints and does not validate legal matrices.

## `sources/bpf-next/include/dt-bindings/net/qca-ar803x.h`
Purpose: drive-strength constants for Qualcomm Atheros AR803x PHY configuration. Important symbols: `AR803X_STRENGTH_FULL`, `...HALF`, `...QUARTER`. Dependencies/integration: used by PHY DT properties that tune output strength. Risks/study notes: simple enum, but the semantic scale is relative rather than numeric current in mA.

## `sources/bpf-next/include/dt-bindings/net/renesas,r9a09g077-pcs-miic.h`
Purpose: Media Interface Connection Matrix endpoint constants for Renesas R9A09G077. Important symbols: `ETHSS_GMAC*`, `ETHSS_ESC_PORT*`, and `ETHSS_ETHSW_PORT*`, paired with a detailed comment table explaining `SW_MODE[2:0]` routing. Dependencies/integration: used by DT to describe MAC-to-port function assignment. Risks/study notes: the include guard contains a visible spelling typo (`RENASAS`), which is usually harmless but sloppy; valid combinations are constrained by the matrix table, not by the macros themselves.

## `sources/bpf-next/include/dt-bindings/net/ti-dp83867.h`
Purpose: DT constants for TI DP83867 PHY configuration. Important symbols: FIFO depth encodings `DP83867_PHYCR_FIFO_DEPTH_*`, RGMII internal delay steps `DP83867_RGMIIDCTL_*`, clock-output selections `DP83867_CLK_O_SEL_*`, and the special off sentinel `DP83867_CLK_O_SEL_OFF`. Dependencies/integration: used by the TI PHY driver when parsing DT tuning properties. Risks/study notes: the delay values are encoded register fields, not time values; `..._OFF` is a full-width sentinel and must not be treated like a normal mux selection.

## `sources/bpf-next/include/dt-bindings/net/ti-dp83869.h`
Purpose: DT constants for TI DP83869 PHY configuration. Important symbols: FIFO depth encodings, clock-output selections, and operational mode selectors such as `DP83869_RGMII_COPPER_ETHERNET`, `...SGMII_BRIDGE`, and media-converter modes. Dependencies/integration: parsed by the PHY driver to program interface and bridging behavior. Risks/study notes: unlike DP83867, this header adds full mode-selection enums, so boards can accidentally describe incompatible link topologies if the wrong mode is chosen.

## `sources/bpf-next/include/dt-bindings/nvmem/microchip,sama7g5-otpc.h`
Purpose: helper macro for SAMA7G5 OTPC NVMEM packet addressing. Important symbols: `OTP_PKT(id)` multiplying the logical packet ID by 4. Dependencies/integration: used by NVMEM cell definitions where the provider exposes a stride of 4 bytes. Risks/study notes: the comment is the key contract here; callers must supply packet IDs, not byte offsets.

## `sources/bpf-next/include/dt-bindings/phy/phy-am654-serdes.h`
Purpose: reference-clock selector constants for AM654 SERDES. Important symbols: `AM654_SERDES_CMU_REFCLK`, `...LO_REFCLK`, `...RO_REFCLK`. Dependencies/integration: used in DT properties for TI AM654 SERDES configuration. Risks/study notes: tiny enum, but clock-source selection directly affects lane bring-up.

## `sources/bpf-next/include/dt-bindings/phy/phy-cadence.h`
Purpose: common Cadence SERDES DT constants covering SSC mode and per-family refclk/PLL selectors. Important symbols: `CDNS_SERDES_*SSC`, Torrent selectors `CDNS_TORRENT_*`, and Sierra selectors `CDNS_SIERRA_*`. Dependencies/integration: shared by Cadence PHY drivers and DTs for multiple IP families. Risks/study notes: the namespaces are family-specific; a value valid for Torrent is not meaningful for Sierra.

## `sources/bpf-next/include/dt-bindings/phy/phy-imx8-pcie.h`
Purpose: i.MX8 PCIe refclk pad mode selectors. Important symbols: `IMX8_PCIE_REFCLK_PAD_UNUSED`, `...INPUT`, `...OUTPUT`. Dependencies/integration: used by i.MX8 PCIe PHY/controller DT properties to describe board clock topology. Risks/study notes: incorrect pad mode can break shared-clock designs or drive a clock onto a line expected to be input-only.

## `sources/bpf-next/include/dt-bindings/phy/phy-lan966x-serdes.h`
Purpose: lane-index encoding helpers for LAN966x SERDES and RGMII blocks. Important symbols: arithmetic macros `CU(x)`, `SERDES6G(x)`, `RGMII(x)`, and corresponding `*_MAX` / `SERDES_MAX` limits. Dependencies/integration: lets DT and drivers refer to heterogeneous lane groups in one linear namespace. Risks/study notes: values are computed rather than listed, so understanding the ranges matters more than memorizing individual numbers.

## `sources/bpf-next/include/dt-bindings/phy/phy-lantiq-vrx200-pcie.h`
Purpose: mode selectors for the Lantiq VRX200 PCIe PHY reference clock and SSC combinations. Important symbols: `LANTIQ_PCIE_PHY_MODE_*` covering 25/36/100 MHz with and without SSC. Dependencies/integration: used by DT to tune PHY operating mode. Risks/study notes: this header has no include guard, unlike most others here; repeated inclusion is usually benign because the macro definitions match, but it is still a maintainability defect.

## `sources/bpf-next/include/dt-bindings/phy/phy-ocelot-serdes.h`
Purpose: lane-index encoding helpers for Ocelot SERDES blocks. Important symbols: `SERDES1G(x)`, `SERDES6G(x)`, `*_MAX`, and `SERDES_MAX`. Dependencies/integration: used by DT/driver code to address 1G and 6G SERDES instances in one namespace. Risks/study notes: like LAN966x, these are computed ranges, so off-by-one mistakes are the main hazard.

## `sources/bpf-next/include/dt-bindings/phy/phy-pistachio-usb.h`
Purpose: reference-clock source selectors for the Pistachio USB PHY. Important symbols: `REFCLK_XO_CRYSTAL`, `REFCLK_X0_EXT_CLK`, `REFCLK_CLK_CORE`. Dependencies/integration: used by DT to describe where the PHY derives its reference clock. Risks/study notes: the `X0` spelling in `REFCLK_X0_EXT_CLK` stands out and should be treated as the canonical token, not “corrected” locally.

## `sources/bpf-next/include/dt-bindings/phy/phy-qcom-qmp.h`
Purpose: clock and PHY index constants for Qualcomm QMP blocks. Important symbols: clock indices for USB4/USB3/DP combos (`QMP_USB43DP_*`) and PCIe (`QMP_PCIE_*`), plus PHY indices for USB3 vs DP halves. Dependencies/integration: used by DT clock/phy specifiers and QMP drivers that expose multiple child outputs. Risks/study notes: the same small integers are reused per logical group, so consumers need the correct property context.

## `sources/bpf-next/include/dt-bindings/phy/phy-qcom-qusb2.h`
Purpose: tuning-field constants for Qualcomm QUSB2 PHYs. Important symbols: `QUSB2_V2_HSTX_TRIM_*`, `QUSB2_V2_PREEMPHASIS_*`, and preemphasis width enums. Dependencies/integration: used by DT properties parsed into PHY trim registers. Risks/study notes: these are raw field encodings, not physical units; the naming encodes the intended current/percentage mapping.

## `sources/bpf-next/include/dt-bindings/phy/phy-ti.h`
Purpose: clock index constants for TI WIZ/SERDES bindings. Important symbols: mux clocks `TI_WIZ_PLL0_REFCLK`, `...PLL1_REFCLK`, `...REFCLK_DIG`, plus `TI_WIZ_PHY_EN_REFCLK` in a separate “misc” range. Dependencies/integration: used by TI SERDES/WIZ clock providers and their DT consumers. Risks/study notes: the sparse numbering reserves room for future expansion; code should not assume a dense contiguous list.

## `sources/bpf-next/include/dt-bindings/phy/phy.h`
Purpose: generic PHY framework type and polarity constants. Important symbols: `PHY_TYPE_*` across SATA/PCIe/USB/UFS/DP/XPCS/SGMII/etc. and polarity selectors `PHY_POL_*`. Dependencies/integration: shared broadly by DT bindings for generic PHY consumers/providers. Risks/study notes: this is cross-subsystem vocabulary, so stability matters; adding new `PHY_TYPE_*` values affects many bindings.

## `sources/bpf-next/include/dt-bindings/pinctrl/am33xx.h`
Purpose: AM33xx-specific pinctrl constants layered on top of OMAP pinctrl bindings. Important symbols: it includes `dt-bindings/pinctrl/omap.h`, undefines inherited macros, then redefines AM33xx-specific pull/input/slew flags, convenience `PIN_*` states, and a full pad-offset table from `AM335X_PIN_GPMC_AD0` through `AM335X_PIN_USB1_DRVVBUS`. Dependencies/integration: intended for DTS pinmux entries on AM335x-class SoCs. Risks/study notes: this header deliberately overrides generic OMAP macros, so include order matters; the offset constants are hardware register offsets, not GPIO numbers.

## `sources/bpf-next/include/dt-bindings/pinctrl/am43xx.h`
Purpose: AM43xx pinctrl bit definitions and helper macros. Important symbols: mux mode constants `MUX_MODE0..9`, pull/input/slew/wakeup bits, deep-sleep `DS0_*` configuration macros, general `PIN_*` helpers, and `AM4372_IOPAD(pa, val)`. Dependencies/integration: used in DTS to emit pinctrl-single style cells. Risks/study notes: `AM4372_IOPAD(pa, val)` intentionally expands to two adjacent cells rather than a normal C expression, so it only makes sense inside DT value lists.

## `sources/bpf-next/include/dt-bindings/pinctrl/amlogic,pinctrl.h`
Purpose: Amlogic bank IDs and a compact pinmux encoding macro. Important symbols: `AMLOGIC_GPIO_*` bank numbers for normal and special banks, and `AML_PINMUX(bank, offset, mode)`. Dependencies/integration: used by Amlogic pinctrl bindings to pack bank/offset/mode into one integer. Risks/study notes: the encoding is custom bit packing; users must pass bank-local offsets, not global GPIO numbers.

## `sources/bpf-next/include/dt-bindings/pinctrl/apple.h`
Purpose: compact Apple pinmux encoding helpers. Important symbols: `APPLE_PINMUX(pin, func)`, `APPLE_PIN(pinmux)`, and `APPLE_FUNC(pinmux)`. Dependencies/integration: used by Apple pinctrl bindings to pack and unpack pin/function pairs. Risks/study notes: very small API surface; function occupies the high 16 bits, so callers should not exceed that field width.

## `sources/bpf-next/include/dt-bindings/pinctrl/at91.h`
Purpose: common AT91 pinctrl configuration flags, port IDs, and peripheral-function IDs. Important symbols: bit flags like `AT91_PINCTRL_PULL_UP`, drive strength and slew-rate enums, `AT91_PIO*` bank indices, and `AT91_PERIPH_*` function selectors. Dependencies/integration: shared by AT91 pinctrl DTs and drivers. Risks/study notes: some macros are masks/bitfields while others are plain enums; `AT91_PINCTRL_OUTPUT_VAL(x)` and debounce helpers embed caller-provided values directly.

## `sources/bpf-next/include/dt-bindings/pinctrl/bcm2835.h`
Purpose: BCM2835 pin function and pull-state constants. Important symbols: `BCM2835_FSEL_*` alternate-function selectors and `BCM2835_PUD_*` pull settings. Dependencies/integration: used by Raspberry Pi/Broadcom pinctrl bindings. Risks/study notes: the `ALT*` numbering is hardware-specific and non-monotonic relative to the peripheral labels.

## `sources/bpf-next/include/dt-bindings/pinctrl/brcm,pinctrl-stingray.h`
Purpose: Broadcom Stingray pinmux mode and pad-attribute constants. Important symbols: mux modes `MODE_*`, plus composable pad flags/masks for slew rate, drive strength, pull-up/down, input disable, and hysteresis. Dependencies/integration: used by DT to describe both mux selection and pad electrical configuration. Risks/study notes: each configurable attribute has a separate `_MASK`, implying read-modify-write style driver handling rather than plain value replacement.

## `sources/bpf-next/include/dt-bindings/pinctrl/dm814x.h`
Purpose: DM814x-specific pinctrl overrides on top of OMAP definitions. Important symbols: redefined `INPUT_EN`, `PULL_UP`, `PULL_DISABLE`, updated convenience `PIN_*` macros, and removal of unsupported off-mode macros. Dependencies/integration: used by DM814x DTS pinmux entries via the generic OMAP binding model. Risks/study notes: the comment documents a hardware-erratum caveat for older silicon where boot firmware must set bit 18 for 3.3V I/O safety; this header intentionally does not bake that workaround into every mux macro.

## `sources/bpf-next/include/dt-bindings/pinctrl/dra.h`
Purpose: DRA7 pinctrl mux, pad, wakeup, and IODELAY helper constants. Important symbols: `MUX_MODE0..15`, `MUX_VIRTUAL_MODE*`, `MODE_SELECT`, pull/input/slew/wakeup bits, convenience `PIN_*` states, `DRA7XX_CORE_IOPAD(pa, val)`, and delay helpers `A_DELAY_PS` / `G_DELAY_PS`. Dependencies/integration: used by DRA7 DTS pinctrl and iodelay nodes. Risks/study notes: `DRA7XX_CORE_IOPAD` is another two-cell DTS macro, not a normal C operator expression; “virtual mode” is explicitly noted as glitch-prone.

## `sources/bpf-next/include/dt-bindings/pinctrl/hisi.h`
Purpose: HiSilicon pinctrl constants for muxing, pulls, and drive strength. Important symbols: `MUX_M0..M7`, pull masks, several drive-strength families (`DRIVE1_*`, `DRIVE3_*`, `DRIVE6_*`, `DRIVE7_*`) and corresponding masks. Dependencies/integration: used by HiSilicon pinctrl DT bindings across SoC variants. Risks/study notes: different `DRIVE*` families clearly target different controller implementations, so mixing them on the wrong SoC would silently misprogram electrical settings.

## `sources/bpf-next/include/dt-bindings/pinctrl/k210-fpioa.h`
Purpose: full function table and helper macros for Kendryte K210 FPIOA pinmuxing. Important symbols: `K210_PCF_*` enumerating 256 possible functions, `K210_FPIOA(pin, func)` packing pin/function, and power-domain selectors `K210_PC_POWER_*`. Dependencies/integration: used by K210 DTS pinmux descriptions. Risks/study notes: the header depends on `GENMASK(7, 0)` for `K210_PCF_MASK` without including a definition locally, so inclusion context matters; the table is effectively ABI data derived from the vendor SDK.

## `sources/bpf-next/include/dt-bindings/pinctrl/keystone.h`
Purpose: Keystone pinctrl mux/pad constants and offset helpers. Important symbols: `MUX_MODE0..5`, buffer-class selectors, pull config bits, `KEYSTONE_IOPAD_OFFSET(pa, offset)`, and `K2G_CORE_IOPAD(pa)`. Dependencies/integration: used by TI Keystone/K2G DTS pinmux entries. Risks/study notes: offset helpers convert absolute padconf addresses into controller-relative offsets, so passing an already-relative offset would double-apply the subtraction.

## `sources/bpf-next/include/dt-bindings/pinctrl/lochnagar.h`
Purpose: pin number namespaces for Cirrus Lochnagar1 and Lochnagar2 boards. Important symbols: `LOCHNAGAR1_PIN_*` and a much larger `LOCHNAGAR2_PIN_*` table covering reset GPIOs, codec/DSP GPIOs, audio serial pins, UARTs, DMIC/PDM lines, I2C, and clocks. Dependencies/integration: used by board-level pinctrl/GPIO bindings for these FPGA/audio platforms. Risks/study notes: Lochnagar1 and Lochnagar2 have separate numbering spaces; consumers must pick the right namespace for the board revision.

## `sources/bpf-next/include/dt-bindings/pinctrl/mediatek,mt8188-pinfunc.h`
Purpose: generated pin/function mux table for MediaTek MT8188. Important symbols: thousands of `PINMUX_GPIO<n>__FUNC_<...>` macros that encode pin number plus mux function via `MTK_PIN_NO()` from `mt65xx.h`; suffixes like `I0`, `I1`, `O`, `B0`, `B1` are part of the generated naming scheme. Dependencies/integration: included by MT8188 DTS files to describe concrete pinmux states. Risks/study notes: this is large data, not logic; correctness hinges on exact token names and packed values, and the header guard terminator comment uses `__MEDIATEK_MT8188-PINFUNC_H`, which differs stylistically from the macro name but not functionally.

## `sources/bpf-next/include/dt-bindings/pinctrl/mt65xx.h`
Purpose: common MediaTek pinctrl packing helpers and pull/drive constants. Important symbols: `MTK_PIN_NO`, `MTK_GET_PIN_NO`, `MTK_GET_PIN_FUNC`, pull-up/down resistor selection encodings, and standardized drive-strength values in mA. Dependencies/integration: base dependency for generated MediaTek pinmux headers like MT8188 and MT6779. Risks/study notes: the packed format uses the upper bits for pin number and low nibble for function, so function values above 15 would not fit this scheme.

## `sources/bpf-next/include/dt-bindings/pinctrl/mt6779-pinfunc.h`
Purpose: generated pin/function mux table for MediaTek MT6779. Important symbols: `PINMUX_GPIO<n>__FUNC_<name>` macros, all packed using `MTK_PIN_NO()` from `mt65xx.h`. Dependencies/integration: used directly in MT6779 DTS pinctrl nodes. Risks/study notes: like the MT8188 header, it is effectively generated ABI data; token names are long and dense, so copy/paste or manual edits are high-risk.


