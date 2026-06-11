## `sources/bpf-next/include/dt-bindings/gpio/aspeed-gpio.h`
Purpose: Aspeed DT GPIO cell-0 naming; symbols: `ASPEED_GPIO_PORT_A..AC` plus `ASPEED_GPIO(port, offset)` mapping `port * 8 + offset`; deps: includes generic [`gpio.h`](#) flags header; role: DTS-side GPIO specifiers for Aspeed controllers; risk/study note: assumes 8 pins per port and does no offset validation.

## `sources/bpf-next/include/dt-bindings/gpio/gpio.h`
Purpose: common GPIO flag bit assignments for DT specifier flag cells; symbols: polarity, single-ended/open-drain, persistence, pull-up/down/disable bits plus composed `GPIO_OPEN_DRAIN`/`GPIO_OPEN_SOURCE`; deps: none; role: shared ABI across many GPIO bindings; risk/study note: these are bitfields, so consumers must combine them rather than treat them as enums.

## `sources/bpf-next/include/dt-bindings/gpio/meson-a1-gpio.h`
Purpose: flat GPIO ID map for Meson A1 banks `GPIOP/B/X/F/A`; symbols: sequential constants `0..61`; deps: none; role: DTS pin IDs for the matching Amlogic GPIO driver; risk/study note: numbering is single-chip and bank-local names are just aliases over one contiguous index space.

## `sources/bpf-next/include/dt-bindings/gpio/meson-axg-gpio.h`
Purpose: Meson AXG GPIO IDs split across two GPIO chips; symbols: AO chip `GPIOAO_*`, `GPIO_TEST_N`, and second-chip `GPIOZ/BOOT/GPIOA/GPIOX/GPIOY`; deps: none; role: DT pin IDs for separate controller instances; risk/study note: both chips restart numbering at `0`, so IDs are only valid relative to the controller node.

## `sources/bpf-next/include/dt-bindings/gpio/meson-g12a-gpio.h`
Purpose: Meson G12A GPIO IDs with AO and main chips; symbols: AO `GPIOAO_*`, `GPIOE_*`; main `GPIOZ/H/BOOT/C/A/X`; deps: none; role: DT pin numbering for G12A GPIO controllers; risk/study note: repeated zero-based numbering across chips is intentional and controller-scoped.

## `sources/bpf-next/include/dt-bindings/gpio/meson-gxbb-gpio.h`
Purpose: Meson GXBB SoC GPIO definitions; symbols: AO group `GPIOAO_*`/`GPIO_TEST_N` and main-bank IDs across `GPIOZ/H/BOOT/CARD/GPIODV/Y/X/CLK`; deps: none; role: DTS binding constants; risk/study note: large contiguous main-chip ranges encode hardware order, not alphabetical bank order.

## `sources/bpf-next/include/dt-bindings/gpio/meson-gxl-gpio.h`
Purpose: Meson GXL GPIO numbering for AO and main chips; symbols: `GPIOAO_*`, `GPIO_TEST_N`, and main `GPIOZ/H/BOOT/CARD/GPIODV/X/CLK`; deps: none; role: DT-facing GPIO identifiers; risk/study note: values are controller-local and not interchangeable with GXBB despite similar bank names.

## `sources/bpf-next/include/dt-bindings/gpio/meson-s4-gpio.h`
Purpose: Meson S4 single-chip GPIO ID map; symbols: banks `GPIOB/C/E/D/H/X/Z` plus `GPIO_TEST_N`; deps: none; role: DTS IDs consumed by the Meson S4 GPIO driver; risk/study note: sparse bank sizes mean arithmetic by bank letter is unsafe without this table.

## `sources/bpf-next/include/dt-bindings/gpio/meson8-gpio.h`
Purpose: Meson8 GPIO IDs over two chips; symbols: first chip spans `GPIOX/Y/DV/H/Z/CARD/BOOT`, second chip spans `GPIOAO_*`, `GPIO_BSD_EN`, `GPIO_TEST_N`; deps: none; role: DT constants for legacy Meson8 controllers; risk/study note: boot/card banks are placed into one linear namespace per chip, so bank boundaries matter when auditing IDs.

## `sources/bpf-next/include/dt-bindings/gpio/meson8b-gpio.h`
Purpose: Meson8b GPIO definitions for EE(CBUS) and AO chips; symbols: sparse EE mappings across `GPIOX/Y/DV/H/CARD/BOOT/DIF_*`, AO mappings `GPIOAO_*`; deps: none; role: DTS pin constants; risk/study note: visible gaps in bank numbering preserve hardware mux numbering rather than a dense logical sequence.

## `sources/bpf-next/include/dt-bindings/gpio/msc313-gpio.h`
Purpose: GPIO IDs for MSC313-family and SSD20xD SoCs; symbols: sequential base-and-offset families like `MSC313_GPIO_FUART_*`, `SSD20XD_GPIO_TTL*`, `SSD20XD_GPIO_GPIO*`; deps: none; role: DT constants for pin-capable peripheral groups; risk/study note: derived macros reduce drift, but the two SoC families define separate incompatible namespaces in one header.

## `sources/bpf-next/include/dt-bindings/gpio/nvidia,tegra264-gpio.h`
Purpose: Tegra264 GPIO specifier helpers; symbols: main, AON, and `UPHY` port enums plus `TEGRA264_*_GPIO(port, offset)` macros; deps: includes generic GPIO flags header; role: DT cell-0 encoding for three Tegra264 controller classes; risk/study note: all helpers assume 8 pins per port and rely on the caller selecting the correct controller domain.

## `sources/bpf-next/include/dt-bindings/gpio/tegra-gpio.h`
Purpose: legacy generic Tegra GPIO port encoding; symbols: `TEGRA_GPIO_PORT_A..FF` and `TEGRA_GPIO(port, offset)`; deps: includes generic GPIO flags; role: DT cell-0 construction for earlier Tegra bindings; risk/study note: macro is purely arithmetic and cannot catch invalid port/offset combinations.

## `sources/bpf-next/include/dt-bindings/gpio/tegra186-gpio.h`
Purpose: Tegra186 split main/AON GPIO encoding; symbols: `TEGRA186_MAIN_GPIO_PORT_*`, `TEGRA186_AON_GPIO_PORT_*`, and corresponding arithmetic macros; deps: includes generic GPIO flags; role: DT specifier construction per controller block; risk/study note: same numeric offsets can exist in both domains, so phandle context is required.

## `sources/bpf-next/include/dt-bindings/gpio/tegra194-gpio.h`
Purpose: Tegra194 GPIO IDs for main and AON controllers; symbols: main ports `A..Z,FF,GG`, AON ports `AA..EE`, with arithmetic helper macros; deps: includes generic GPIO flags; role: DTS construction aid; risk/study note: split namespaces intentionally restart at zero per controller.

## `sources/bpf-next/include/dt-bindings/gpio/tegra234-gpio.h`
Purpose: Tegra234 DT GPIO constants; symbols: main ports `A..Z,AC..AG`, AON ports `AA..GG`, and helper macros; deps: includes generic GPIO flags; role: GPIO cell encoding for Orin-class bindings; risk/study note: missing letters are part of the hardware port layout, not omissions in the header.

## `sources/bpf-next/include/dt-bindings/gpio/tegra241-gpio.h`
Purpose: Tegra241 GPIO binding constants; symbols: small main-port set `A..L`, AON ports `AA/BB`, arithmetic helper macros; deps: includes generic GPIO flags; role: DTS-side controller-local GPIO ID formation; risk/study note: compact port set suggests SoC-specific truncation, so generic Tegra assumptions do not apply.

## `sources/bpf-next/include/dt-bindings/gpio/tegra256-gpio.h`
Purpose: Tegra256 main-controller GPIO encoding; symbols: only `TEGRA256_MAIN_GPIO_PORT_A..D` and `TEGRA256_MAIN_GPIO()`; deps: includes generic GPIO flags; role: very small DT GPIO namespace; risk/study note: only one controller class is exposed here, unlike newer Tegra split-domain headers.

## `sources/bpf-next/include/dt-bindings/gpio/uniphier-gpio.h`
Purpose: Uniphier GPIO/IRQ arithmetic helpers; symbols: `UNIPHIER_GPIO_LINES_PER_BANK`, `UNIPHIER_GPIO_IRQ_OFFSET`, `UNIPHIER_GPIO_PORT(bank,line)`, `UNIPHIER_GPIO_IRQ(n)`; deps: none; role: DTS encoding of banked GPIOs and their derived IRQ numbers; risk/study note: IRQ offset hardcodes `15` banks, so this is binding ABI, not a tunable.

## `sources/bpf-next/include/dt-bindings/i2c/i2c.h`
Purpose: I2C address-property flags; symbols: `I2C_TEN_BIT_ADDRESS` and `I2C_OWN_SLAVE_ADDRESS` in the top bits; deps: none; role: DT flags attached to I2C addresses/specifiers; risk/study note: these are flag bits layered onto address values, so consumers must mask carefully.

## `sources/bpf-next/include/dt-bindings/i3c/i3c.h`
Purpose: small bitfield set for I3C-related I2C timing/filter config; symbols: `I2C_FM`, `I2C_FM_PLUS`, and filter selection bits in positions 4 and 5; deps: none; role: DT encoding for controllers that need these mode flags; risk/study note: some modes are zero-valued defaults, so absence of bits is semantically meaningful.

## `sources/bpf-next/include/dt-bindings/iio/adc/adi,ad4695.h`
Purpose: AD4695 ADC DT constants; symbols: special common-mode markers `REFGND`/`COM`, trigger event IDs `BUSY/ALERT`, trigger pin IDs `GP0/GP2/GP3`; deps: none; role: device-tree configuration of channel mode and trigger routing; risk/study note: `0xFF/0xFE` are sentinel values, not ordinary channel numbers.

## `sources/bpf-next/include/dt-bindings/iio/adc/adi,ad7606.h`
Purpose: AD7606 trigger-event enum; symbols: `AD7606_TRIGGER_EVENT_BUSY` and `...FRSTDATA`; deps: none; role: DT selection of which hardware event drives trigger behavior; risk/study note: tiny enum means driver must own all other semantics.

## `sources/bpf-next/include/dt-bindings/iio/adc/adi,ad7768-1.h`
Purpose: AD7768-1 trigger-source selectors; symbols: `SYNC_OUT`, `GPIO3`, `DRDY`; deps: none; role: DT configuration of sync/trigger source; risk/study note: values are driver ABI and not generic across ADI ADCs.

## `sources/bpf-next/include/dt-bindings/iio/adc/at91-sama5d2_adc.h`
Purpose: AT91/SAMA ADC channel indices for special functions; symbols: touch `X/Y/P` channels and SAMA7G5 temp channel `31`; deps: none; role: DT references to non-ordinary ADC inputs; risk/study note: channel numbers are SoC-specific overlays on the ADC channel map.

## `sources/bpf-next/include/dt-bindings/iio/adc/fsl-imx25-gcq.h`
Purpose: i.MX25 ADC reference-source enums; symbols: positive refs `YP/XP/EXT/INT` and negative refs `XN/YN/NGND/NGND2`; deps: none; role: DT configuration of touchscreen/ADC reference routing; risk/study note: names imply analog mux semantics, so pairing rules live in the driver, not here.

## `sources/bpf-next/include/dt-bindings/iio/adc/gehc,pmc-adc.h`
Purpose: GEHC PMC ADC channel-type enum; symbols: `VOLTAGE` and `CURRENT`; deps: none; role: DT description of per-channel measurement type; risk/study note: binary enum suggests mutually exclusive channel specialization.

## `sources/bpf-next/include/dt-bindings/iio/adc/ingenic,adc.h`
Purpose: Ingenic ADC channel indices; symbols: general-purpose, battery, touch panel, and auxiliary channel IDs; deps: none; role: DT naming of fixed-function ADC channels; risk/study note: channel aliases like `AUX` and `AUX0` coexist, so use the exact constant expected by the binding.

## `sources/bpf-next/include/dt-bindings/iio/adc/mediatek,mt6357-auxadc.h`
Purpose: MT6357 AUXADC channel IDs; symbols: battery, current sense, charger detect, multiple temperature inputs, and `VBAT`; deps: none; role: DTS channel references for PMIC ADC consumers; risk/study note: numbering is PMIC-local and differs across close Mediatek PMIC revisions.

## `sources/bpf-next/include/dt-bindings/iio/adc/mediatek,mt6358-auxadc.h`
Purpose: MT6358 AUXADC channel list; symbols: adds `VBIF` and `VGPU_TEMP` versus nearby variants; deps: none; role: PMIC channel IDs for DT; risk/study note: similar names across MT6357/58/59 hide different numeric assignments.

## `sources/bpf-next/include/dt-bindings/iio/adc/mediatek,mt6359-auxadc.h`
Purpose: MT6359 AUXADC channel IDs; symbols: temperature rails plus `VBAT` and `IBAT`; deps: none; role: DT channel selection for PMIC ADC clients; risk/study note: this header drops some channels present in MT6358, so reuse across PMICs is unsafe.

## `sources/bpf-next/include/dt-bindings/iio/adc/mediatek,mt6363-auxadc.h`
Purpose: MT6363 AUXADC channel map; symbols: system/temp rails and `VIN1..VIN7`; deps: none; role: DT binding constants for the PMIC ADC; risk/study note: broader VIN set indicates external-input usage beyond battery/thermal sensing.

## `sources/bpf-next/include/dt-bindings/iio/adc/mediatek,mt6370_adc.h`
Purpose: MT6370 ADC channel IDs; symbols: bus, system, battery, current, charger, and `CHAN_MAX`; deps: none; role: DT reference values for charger/PMIC ADC channels; risk/study note: `CHAN_MAX` is a count/sentinel, not a selectable channel.

## `sources/bpf-next/include/dt-bindings/iio/adc/mediatek,mt6373-auxadc.h`
Purpose: MT6373 AUXADC channels; symbols: chip/rail temperatures and `VIN1..VIN7`; deps: none; role: DTS channel indexing; risk/study note: compact map suggests this PMIC exposes only a subset of the richer AUXADC families.

## `sources/bpf-next/include/dt-bindings/iio/addac/adi,ad74413r.h`
Purpose: AD74413R per-channel function enum; symbols: high-Z, voltage/current input/output, resistance, digital input, HART-capable modes, and min/max bounds; deps: none; role: DT configuration of channel operating mode; risk/study note: mode values are dense except for semantics, so validation should use `CH_FUNC_MIN/MAX`.

## `sources/bpf-next/include/dt-bindings/iio/adi,ad5592r.h`
Purpose: AD5592R channel mode and off-state enums; symbols: `ADC/DAC/DAC_AND_ADC/GPIO`, plus off-state pull/down/output/tristate options; deps: none; role: DT configuration of multifunction channel roles; risk/study note: `CH_MODE_GPIO` jumps to `8`, so modes are encoded fields, not just ordinal sequence.

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pm7325.h`
Purpose: PM7325-specific ADC7 channel aliases; symbols: fixed `PM7325_SID`-qualified macros built from base `ADC7_*` IDs, including pull-up variants and `GPIO4_DIV3`; deps: includes `qcom,spmi-vadc.h`; role: DT-friendly PMIC-local channel constants; risk/study note: `PM7325_SID` is overrideable before include, so build-order can intentionally retarget the namespace.

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pm8350.h`
Purpose: PM8350 ADC7 aliases parameterized by runtime `sid`; symbols: function-like macros for base, pull-up, divider, and `VPH_PWR` channels; deps: includes `qcom,spmi-vadc.h`; role: reusable DT constants when the same PMIC can appear at multiple SIDs; risk/study note: unlike fixed-SID headers, this one pushes SID selection to the call site.

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pm8350b.h`
Purpose: PM8350B ADC7 fixed-SID aliases; symbols: default `PM8350B_SID 3`, extra channels like `AMUX_THM6`, `CHG_TEMP`, `CC1_ID`, `VBAT_SNS`, `SBUx`; deps: includes `qcom,spmi-vadc.h`; role: PMIC-specific DT channel names; risk/study note: richer channel set than PM8350 means headers are not interchangeable.

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pmk8350.h`
Purpose: PMK8350 ADC7 channel aliases; symbols: default SID `0`, thermistor channels and pull-up variants only; deps: includes `qcom,spmi-vadc.h`; role: simplified PMIC ADC channel naming; risk/study note: no GPIO/divider/VPH channels are exposed here, so consumers must not assume the full ADC7 feature set.

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pmr735a.h`
Purpose: PMR735A ADC7 aliases; symbols: default SID `4`, base refs plus `GPIO1..3` and their `100K_PU` forms; deps: includes `qcom,spmi-vadc.h`; role: DT IDs for a narrow GPIO-sensing PMIC ADC; risk/study note: only 100k pull-up variants are provided, unlike fuller PMIC headers.

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pmr735b.h`
Purpose: PMR735B ADC7 aliases; symbols: same shape as PMR735A but default SID `5`; deps: includes `qcom,spmi-vadc.h`; role: separate PMIC instance namespace; risk/study note: identical channel repertoire with different SID means copy-paste mistakes silently target the wrong device.

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-smb139x.h`
Purpose: SMB139x ADC7 aliases for two charger instances; symbols: `SMB_TEMP`, `ICHG_SMB`, `IIN_SMB` for `SMB139x_1` and `_2`; deps: includes `qcom,spmi-vadc.h`; role: DT channel names for dual SMB139x devices; risk/study note: header depends on `SMB139x_1_SID`/`SMB139x_2_SID` being defined elsewhere, which is a hidden preprocessor dependency.

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-vadc.h`
Purpose: base Qualcomm VADC/ADC5/ADC7 channel ABI; symbols: large sets of raw mux channels, pull-up variants, divider variants, current-sense channels, and PMIC5/PMIC7-specific IDs; deps: none; role: foundational ID catalog included by PMIC-specific headers and drivers; risk/study note: many names differ only by pull-up/divider suffix, and repeated numeric patterns encode hardware measurement modes rather than distinct pins.

## `sources/bpf-next/include/dt-bindings/iio/temperature/thermocouple.h`
Purpose: thermocouple type enum for temperature bindings; symbols: types `B/E/J/K/N/R/S/T`; deps: none; role: DT selection of sensor transfer curve family; risk/study note: values are compact enum tags, not standard ASCII/type letters.

## `sources/bpf-next/include/dt-bindings/input/atmel-maxtouch.h`
Purpose: Atmel maXTouch wakeup-source enum; symbols: `NONE`, `I2C_SCL`, `GPIO`; deps: none; role: DT configuration of wake mechanism; risk/study note: binding exposes policy only, electrical details live elsewhere in the node.

## `sources/bpf-next/include/dt-bindings/input/cros-ec-keyboard.h`
Purpose: canned ChromeOS EC keyboard matrix maps; symbols: `CROS_STD_TOP_ROW_KEYMAP`, `CROS_STD_MAIN_KEYMAP`, and V30 variants expanding to many `MATRIX_KEY(..., KEY_...)` entries; deps: implicit dependency on `MATRIX_KEY` and `KEY_*` definitions, but no include here; role: reusable DTS keymap fragments; risk/study note: inclusion order matters, and the macros encode sparse matrix positions rather than a simple row-major table.

## `sources/bpf-next/include/dt-bindings/input/gpio-keys.h`
Purpose: gpio-keys event-action enum; symbols: `EV_ACT_ANY`, `EV_ACT_ASSERTED`, `EV_ACT_DEASSERTED`; deps: none; role: DT policy for when key events fire relative to signal level transitions; risk/study note: these values describe trigger conditions, not Linux input event types.

## `sources/bpf-next/include/dt-bindings/input/input.h`
Purpose: common input-binding helpers; symbols: includes `linux-event-codes.h` and defines packed `MATRIX_KEY(row,col,code)` as `row<<24 | col<<16 | code`; deps: `linux-event-codes.h`; role: DTS-side encoding of matrix keymaps; risk/study note: rows/cols are truncated to 8 bits and keycodes to 16 bits.

## `sources/bpf-next/include/dt-bindings/input/linux-event-codes.h`
Purpose: DT-safe export of Linux input UAPI codes; symbols: exhaustive `EV_*`, `KEY_*`, `BTN_*`, `ABS_*`, `REL_*`, `SW_*`, LED/MSC/REP/SND constants and count macros; deps: none; role: canonical source for key/event numeric ABI in DT and C; risk/study note: header explicitly must contain only comments and defines because it is included from DTS.

## `sources/bpf-next/include/dt-bindings/input/ti-drv260x.h`
Purpose: TI DRV260x haptics configuration enums; symbols: calibration modes (`LRA`, `LRA_NO_CAL`, `ERM`) and library selections `LIB_EMPTY`, `ERM_LIB_A..F`, `LIB_LRA`; deps: none; role: DT selection of motor type and waveform library; risk/study note: library values are hardware-specific presets, not generic haptic IDs.

## `sources/bpf-next/include/dt-bindings/interconnect/fsl,imx8mp.h`
Purpose: i.MX8MP interconnect endpoint IDs; symbols: node classes `ICN/ICS/ICM` covering NOC, memory, audio, GPU, HDMI, HSIO, media, video; deps: none; role: DT master/slave IDs for the i.MX interconnect provider; risk/study note: names reflect topology tiers, so identical numeric style from other i.MX SoCs is not portable.

## `sources/bpf-next/include/dt-bindings/interconnect/imx8mm.h`
Purpose: i.MX8MM interconnect IDs; symbols: NOC, DRAM/OCRAM, A53, VPU/GPU/MIPI/HSIO/audio/enet/main nodes; deps: none; role: DTS routing IDs for the ICC framework; risk/study note: starts at `1` for many IDs, so dense zero-based assumptions fail.

## `sources/bpf-next/include/dt-bindings/interconnect/imx8mn.h`
Purpose: i.MX8MN ICC node IDs; symbols: NOC, GPU, MIPI, USB, audio, enet, NAND/SDMA/USDHC/main; deps: none; role: SoC-local interconnect endpoint numbering; risk/study note: endpoint repertoire differs from 8MM/8MQ despite similar naming.

## `sources/bpf-next/include/dt-bindings/interconnect/imx8mq.h`
Purpose: i.MX8MQ interconnect IDs; symbols: NOC, VPU, GPU, DCSS, USB, display, audio, enet, PCIe/main; deps: none; role: DT link IDs for the interconnect provider; risk/study note: distinct display/DCSS topology makes reuse of other i.MX8 tables invalid.

## `sources/bpf-next/include/dt-bindings/interconnect/mediatek,mt8183.h`
Purpose: MT8183 master/slave endpoint tags; symbols: `SLAVE_DDR_EMI` plus `MASTER_*` for MCU, GPU, MM, VPU, display, camera, image, MDP; deps: none; role: DT interconnect endpoints for MediaTek provider; risk/study note: this header is intentionally small and models high-level clients, not detailed fabric internals.

## `sources/bpf-next/include/dt-bindings/interconnect/mediatek,mt8195.h`
Purpose: MT8195 interconnect master/slave IDs; symbols: extends the MT8183 pattern with VPUSYS/MDLA/UFS/PCIe/USB/DBGIF/HRT clients; deps: none; role: DT endpoint naming for a larger MediaTek SoC; risk/study note: `HRT_*` nodes are separate bandwidth domains and should not be mixed with non-HRT IDs.

## `sources/bpf-next/include/dt-bindings/interconnect/mediatek,mt8196.h`
Purpose: MT8196 interconnect IDs; symbols: fine-grained `MASTER_MCU_0..4` plus GPU/MM/VPU/MDLA/UFS/PCIe/USB/WiFi/BT/HRT nodes; deps: none; role: SoC-local endpoint table; risk/study note: expanded MCU and HRT breakdown means older MT8195 DT data cannot be mechanically ported.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,eliza-rpmh.h`
Purpose: Qualcomm Eliza RPMh interconnect IDs grouped by provider/fabric; symbols: multiple local zero-based blocks for aggre NOCs, QUP cores, CNOC, GEM NOC, LPASS, LLCC, MNOC, CDSP, PCIe, and SNOC; deps: none; role: DT endpoint IDs consumed by per-fabric ICC providers; risk/study note: numeric values intentionally repeat across blocks, so IDs are only meaningful within the matching provider node.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,glymur-rpmh.h`
Purpose: Glymur RPMh ICC IDs across many fabrics; symbols: aggre NOCs, QUP-core clock virtual fabric, CNOC, HSCNOC/GEM/MNOC/NSINOC/CDSP/OOBMSS/PCIe east-west fabrics; deps: none; role: DT master/slave IDs for several provider instances; risk/study note: east/west PCIe split introduces many similarly named endpoints that differ only by fabric domain.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,icc.h`
Purpose: common Qualcomm ICC bucket/tag definitions; symbols: buckets `AMC/WAKE/SLEEP`, count `QCOM_ICC_NUM_BUCKETS`, and derived tags including `ACTIVE_ONLY` and `ALWAYS`; deps: none; role: shared policy flags for bandwidth requests across power states; risk/study note: tags are bitmasks derived from bucket indices, so bucket renumbering would be ABI-breaking.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,ipq5332.h`
Purpose: IPQ5332 interconnect IDs; symbols: three local blocks covering PCIe/USB/NSSNOC links, PPE/CSR/CE subfabric, and CNOC AHB; deps: none; role: DT endpoint IDs for networking/router fabrics; risk/study note: master/slave pairs are often explicit mirror IDs, reflecting point-to-point fabric modeling.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,ipq5424.h`
Purpose: IPQ5424 interconnect IDs; symbols: PCIe0-3, USB, NSSNOC, LPASS, CPU/L3, and PPE/CE/EIP subfabric endpoints; deps: none; role: DT numbering for multiple providers on the SoC; risk/study note: separate CPU/L3 and NSSNOC blocks reuse low integers, so provider context is mandatory.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,ipq9574.h`
Purpose: IPQ9574 ICC IDs; symbols: PCIe/USB/NSSNOC/memory-NOC links and an IMEM/PPE/NSS CSR subfabric; deps: none; role: DT endpoints for IPQ9574 interconnect providers; risk/study note: memory-NOC bridge IDs appear in both directions, so naming, not numeric order, should drive interpretation.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,kaanapali-rpmh.h`
Purpose: Kaanapali RPMh ICC endpoint IDs; symbols: aggre/QUP/CNOC/GEM/LPASS/LLCC/MNOC/CDSP/PCIe/SNOC blocks; deps: none; role: DT master/slave IDs for Qualcomm fabric drivers; risk/study note: same endpoint families recur across modern Qualcomm headers, but exact membership and grouping are SoC-specific.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,milos-rpmh.h`
Purpose: Milos RPMh interconnect IDs; symbols: A1/A2 NOCs, QUP cores, CNOC, GEM NOC, LPASS, LLCC, MNOC, CDSP, PCIe ANOC, SNOC; deps: none; role: per-provider DT IDs; risk/study note: this file includes WLAN- and RDPM-related config slaves, so config-fabric coverage is broader than data-fabric names alone suggest.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,msm8909.h`
Purpose: MSM8909 interconnect IDs by BIMC/PCNOC/SNOC fabric; symbols: `MAS_*`, `SLV_*`, and intermediate INT/M-port nodes; deps: none; role: legacy DT endpoint numbering for non-RPMh Qualcomm ICC; risk/study note: IDs restart per fabric section, and older naming uses `MAS/SLV` instead of `MASTER/SLAVE`.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,msm8916.h`
Purpose: MSM8916 interconnect IDs; symbols: SNOC/BIMC/PCNOC blocks with detailed master/slave names for multimedia and peripheral fabrics; deps: none; role: DT routing IDs for older Qualcomm interconnect drivers; risk/study note: one header mixes several provider-local blocks, so duplicate small integers are expected.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,msm8937.h`
Purpose: MSM8937 ICC IDs over BIMC/PCNOC/SNOC/SNOC-MM fabrics; symbols: app/GPU/BLSP/USB/media nodes and many intermediate crossbar nodes; deps: none; role: DT endpoint constants for this SoC’s interconnect topology; risk/study note: SNOC-MM is split out explicitly, unlike some adjacent SoCs.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,msm8939.h`
Purpose: MSM8939 interconnect IDs; symbols: SNOC, multimedia, BIMC, and PCNOC blocks with separate display/video/media masters; deps: none; role: legacy DT IDs; risk/study note: structurally similar to MSM8916 but adds extra SNOC-BIMC/MM split points, so tables should not be shared.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,msm8953.h`
Purpose: MSM8953 interconnect IDs; symbols: BIMC/PCNOC/SNOC/SNOC-MM groups and IPA-related nodes; deps: none; role: DT endpoint numbering for the MSM8953 provider set; risk/study note: USB3 and IPA presence distinguish it from MSM8937 despite otherwise similar fabric naming.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,msm8974.h`
Purpose: MSM8974 interconnect IDs for BIMC/CNOC/MNOC/OCMEM/PNOC/SNOC; symbols: detailed per-fabric masters/slaves including OCMEM and many config services; deps: none; role: DT-visible topology description for a very granular legacy interconnect driver; risk/study note: this file models service/config nodes as ICC endpoints, not just data clients.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,msm8976.h`
Purpose: MSM8976 interconnect IDs; symbols: BIMC, PCNOC, SNOC, and SNOC-MM fabrics with LPASS and IPA participation; deps: none; role: DT endpoint table for the SoC’s fabric providers; risk/study note: naming mixes `MAS_*` legacy style with media-specific masters, so automated normalization is error-prone.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,msm8996-cbf.h`
Purpose: tiny CBF interconnect ID header for MSM8996; symbols: `MASTER_CBF_M4M`, `SLAVE_CBF_M4M`; deps: none; role: DT endpoint IDs for a dedicated CBF provider; risk/study note: separate from the main MSM8996 header, so consumers must bind to the right provider.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,msm8996.h`
Purpose: MSM8996 interconnect IDs across A0/A1/A2 NOCs, BIMC, CNOC, MNOC, PNOC, SNOC; symbols: extensive master/slave/config node set including PCIe/UFS/MMU-related nodes; deps: none; role: DT topology constants for multiple ICC providers; risk/study note: several fabrics are split by function, so identical peripheral names can appear in config and data domains.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,osm-l3.h`
Purpose: Qualcomm OSM/EPSS L3 endpoint tags; symbols: `MASTER_OSM_L3_APPS`/`SLAVE_OSM_L3` and `MASTER_EPSS_L3_APPS`/`SLAVE_EPSS_L3_SHARED`; deps: none; role: DT IDs for L3 cache/frequency-related ICC providers; risk/study note: two minimal namespaces coexist here for different hardware generations.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,qcm2290.h`
Purpose: QCM2290 interconnect IDs; symbols: BIMC/CNOC/SNOC plus virtual `QUP`, `MMNRT`, `MMRT` fabrics; deps: none; role: DT endpoint IDs for both physical and virtual interconnect providers; risk/study note: virtual fabrics use their own local numbering and describe bandwidth classes rather than standalone hardware buses.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,qcs404.h`
Purpose: QCS404 interconnect IDs; symbols: three blocks covering memory, peripheral, and system fabrics; deps: none; role: DT master/slave numbering for the Qualcomm ICC driver; risk/study note: TLMM is split by direction (`NORTH/EAST/SOUTH`), which matters for config routing.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,qcs615-rpmh.h`
Purpose: QCS615 RPMh interconnect IDs; symbols: A1/A2 NOCs, camnoc-uncomp, CNOC, DC NOC, GEM, IPA core, LLCC, MNOC, SNOC, QUP clock virtual block; deps: none; role: DT per-provider endpoint IDs; risk/study note: many blocks start at `1`, so zero is not a universal valid ID.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,qcs8300-rpmh.h`
Purpose: QCS8300 RPMh endpoint IDs; symbols: aggre NOCs, QUP core, large config/gem/lpass/mmss/cdsp/system fabrics, and SAIL DSP path; deps: none; role: DT mapping for a multi-provider Qualcomm interconnect topology; risk/study note: service nodes are split into several `SERVICE_*` variants, indicating multiple logical sinks within one provider.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,qdu1000-rpmh.h`
Purpose: QDU1000 RPMh ICC IDs; symbols: QUP-core, GEM/LLCC, and SNOC-style provider blocks with ECPRI, FEC, Ethernet, modem-offline, PCIe, USB, etc.; deps: none; role: DT endpoint IDs for a networking/modem-focused SoC; risk/study note: several endpoints model cross-domain bridges (`ECPRI_GEMNOC`, `ANOC_SNOC_GSI`) rather than peripherals.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,rpm-icc.h`
Purpose: simpler Qualcomm RPM interconnect request tags; symbols: `RPM_ACTIVE_TAG`, `RPM_SLEEP_TAG`, `RPM_ALWAYS_TAG`; deps: none; role: DT/driver shared bitmask semantics for RPM-managed ICC requests; risk/study note: similar concept to `qcom,icc.h` buckets but not the same ABI.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sa8775p-rpmh.h`
Purpose: SA8775P RPMh endpoint IDs; symbols: aggre1/aggre2, clk_virt, config/DC/GEM, GPDSP, LPASS, MC, MMSS, NSPA/B, PCIe, system NOCs; deps: none; role: DT endpoint numbering for a large multi-provider automotive/mobile SoC; risk/study note: dual display, dual EMAC, and dual NSP fabrics make name suffixes critical.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sar2130p-rpmh.h`
Purpose: SAR2130P RPMh interconnect IDs; symbols: QUP-core, CNOC, GEM, LPASS, LLCC, MNOC, CDSP, PCIe, SNOC blocks; deps: none; role: DT ICC endpoint IDs; risk/study note: this header is smaller but still split across many providers, so repeated low integers are expected.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sc7180.h`
Purpose: SC7180 interconnect IDs; symbols: A1/A2 NOCs, camera-uncomp, NPU/CDSP, CNOC, DC, GEM, LLCC, MNOC, NPU NOC, QUP cores, SNOC; deps: none; role: DT master/slave IDs for modern Qualcomm ICC providers; risk/study note: NPU has both data and config fabrics, so selecting the wrong provider would silently misroute requests.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sc7280.h`
Purpose: SC7280 ICC IDs; symbols: A1/A2 NOCs, QUP cores, CNOC2/CNOC3 split, DC, GEM, LPASS AG, LLCC, MNOC, CDSP, SNOC; deps: none; role: DT endpoint namespace for multiple providers; risk/study note: CNOC is explicitly split into two linked providers, so names like `CNOC2_CNOC3` are bridge endpoints, not clients.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sc8180x.h`
Purpose: SC8180x interconnect IDs; symbols: A1/A2 NOCs, camera-uncomp, NPU, CNOC, DC, GEM, LLCC, MNOC, SNOC, display-specific memory/display subproviders, and QUP cores; deps: none; role: DT IDs for a very large interconnect topology; risk/study note: separate display-only providers mirror general MNOC/LLCC paths with their own IDs.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sc8280xp.h`
Purpose: SC8280XP ICC IDs; symbols: aggre NOCs, clk_virt, config/DC/GEM/LPASS/MC/MMSS/NSP/system fabrics with many PCIe and USB nodes; deps: none; role: DT endpoint IDs for a laptop-class Qualcomm SoC; risk/study note: some historic IPA core IDs are commented out as replaced by RPMh clocks, showing ABI evolution constraints.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sdm660.h`
Purpose: SDM660 interconnect IDs; symbols: A2NOC, BIMC, CNOC, GNOC, MNOC, SNOC blocks with peripheral/media masters and config slaves; deps: none; role: DT endpoint numbering for pre-RPMh Qualcomm fabrics; risk/study note: GNOC appears as its own provider between APSS and memory/SNOC, unlike many nearby SoCs.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sdm670-rpmh.h`
Purpose: SDM670 RPMh ICC IDs; symbols: A1/A2 NOCs, CNOC, DC, GNOC, MEM NOC/LLCC, MNOC, SNOC, and camera-uncomp virtual block; deps: none; role: DT endpoint IDs for RPMh-era providers; risk/study note: MEM NOC block includes LLCC/EBI endpoints inside the same local namespace rather than via a separate tiny header.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sdm845.h`
Purpose: SDM845 ICC IDs; symbols: A1/A2 NOCs, CNOC, DC, GNOC, MEM NOC/LLCC, MNOC, SNOC, camera-uncomp block; deps: none; role: DT provider-local endpoint IDs; risk/study note: includes both `ANOC_PCIE` bridge nodes and standard NOC nodes, so topology is more than simple peripheral-to-memory paths.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sdx55.h`
Purpose: SDX55 interconnect IDs; symbols: LLCC, MEM NOC, and a modem-centric system fabric with IPA/PCIe/USB/EMAC/QPIC/BLSP nodes; deps: none; role: DT endpoint IDs for a modem SoC; risk/study note: only a few providers exist, but many config/data endpoints share one large SNOC-style namespace.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sdx65.h`
Purpose: SDX65 interconnect IDs; symbols: LLCC, MEM NOC, and a large SNOC-like provider with audio, BLSP, QPIC, IPA, PCIe, USB, config and service nodes; deps: none; role: DT ICC endpoint constants; risk/study note: very close to SDX55 structurally, but names and counts differ enough to block table reuse.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sdx75.h`
Purpose: SDX75 ICC IDs; symbols: QUP core, LLCC, CNOC-DC, GEM, PCIe ANOC, and a large system fabric with Ethernet, MVMSS, multiple PCIe, USB, SDCC, and config/service nodes; deps: none; role: DT endpoint numbering for a newer modem platform; risk/study note: some namespaces start at `1`, indicating preserved ABI holes.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm6115.h`
Purpose: SM6115 interconnect IDs; symbols: BIMC, CNOC, SNOC, QUP clock virtual, MMRT, MMNRT blocks; deps: none; role: DT endpoints for low-end Qualcomm ICC providers; risk/study note: separate MMRT/MMNRT virtual providers model real-time vs non-real-time memory paths.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm6350.h`
Purpose: SM6350 ICC IDs; symbols: A1/A2 NOCs, combined virtual block with camera/QUP/LLCC, NPU, CNOC, DC, GEM, MNOC, NPU NOC, SNOC; deps: none; role: DT provider-local endpoint IDs; risk/study note: one virtual block mixes unrelated domains, so provider binding details matter more than macro naming alone.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm7150-rpmh.h`
Purpose: SM7150 RPMh interconnect IDs; symbols: A1/A2 NOCs, camera-uncomp, NPU, CNOC, DC, GEM, LLCC, MNOC, SNOC; deps: none; role: DTS endpoint namespaces for several ICC providers; risk/study note: camera is split into HF/RT/SF/NRT paths, reflecting differentiated bandwidth classes.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8150.h`
Purpose: SM8150 ICC IDs; symbols: A1/A2 NOCs, camera-uncomp, NPU, CNOC, DC, GEM, LLCC, MNOC, SNOC; deps: none; role: DT interconnect endpoint numbering; risk/study note: close to SM7150 but with different peripheral mix and config-node set, so IDs are not portable.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8250.h`
Purpose: SM8250 ICC IDs; symbols: A1/A2 NOCs, NPU, CNOC, DC, GEM, LLCC, MNOC, NPU NOC, SNOC, QUP core virtual block; deps: none; role: DT IDs for a flagship Qualcomm SoC’s interconnect providers; risk/study note: multiple PCIe bridges and separate QUP-core provider add controller-context sensitivity.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8350.h`
Purpose: SM8350 ICC IDs; symbols: A1/A2 NOCs, config/DC/GEM/LPASS/LLCC/MNOC/CDSP/SNOC blocks; deps: none; role: DT endpoint IDs for RPMh ICC providers; risk/study note: unlike SM8250, there is no standalone QUP-core block here, so clock-vs-interconnect responsibilities differ.

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8450.h`
Purpose: SM8450 ICC IDs; symbols: A1/A2 NOCs, QUP-core, CNOC, GEM, LPASS, LLCC (with display-specific pair), MNOC (with display-specific path), CDSP, PCIe ANOC, SNOC; deps: none; role: DT endpoint numbering for several provider instances; risk/study note: display has dedicated memory-path IDs (`*_DISP`), so generic LLCC/MNOC nodes are not always the right sink/source.
