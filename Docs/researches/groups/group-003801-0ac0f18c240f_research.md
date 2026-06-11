## `sources/bpf-next/include/linux/platform_data/i2c-omap.h`
Purpose: OMAP I2C controller platform-data contract for legacy board code. Key symbols: `OMAP_I2C_IP_VERSION_{1,2}`, feature flags such as `NO_FIFO`, `SIMPLE_CLOCK`, bus-shift bits, and `struct omap_i2c_bus_platform_data { clkrate, rev, flags, set_mpu_wkup_lat }`. Depends on `platform_device.h`/`struct device`; integration role is passing SoC-specific IP-version and register-layout quirks into the OMAP I2C driver. Risks/study: the comment warns ID registers cannot distinguish V1 vs V2, so wrong `rev`/flags will misprogram registers; note the bus-shift encoding uses bit flags plus `__SHIFT`.

## `sources/bpf-next/include/linux/platform_data/i2c-pca-platform.h`
Purpose: tiny platform-data header for PCA9564 I2C algorithm users. Key symbols: `struct i2c_pca9564_pf_platform_data { i2c_clock_speed, timeout }`, with clock values defined elsewhere in `linux/i2c-algo-pca.h`. Integration role is board-supplied timing setup for the PCA9564 path. Risks/study: no validation helpers here, so invalid speed enums or timeout units mismatch propagate directly.

## `sources/bpf-next/include/linux/platform_data/i2c-pxa.h`
Purpose: PXA I2C platform configuration. Key symbols: `struct i2c_pxa_platform_data` with `class`, bitfields `use_pio`, `fast_mode`, `high_mode`, plus `master_code` and `rate`. Integration role is selecting transfer mode/speed capabilities for the PXA I2C controller. Risks/study: bitfield ABI/layout is compiler-sensitive in theory, and `master_code` matters only for high-speed master code handling.

## `sources/bpf-next/include/linux/platform_data/i2c-s3c2410.h`
Purpose: Samsung S3C24xx/S5P I2C board-data API. Key symbols: `S3C_IICFLG_FILTER`, `struct s3c2410_platform_i2c`, many `s3c_i2cN_set_platdata()` and `cfg_gpio()` externs, plus `default_i2c_data`. Depends on `struct platform_device`; integration role is legacy arch code copying default/per-bus config into platform devices and optionally wiring GPIO setup callbacks. Risks/study: callback-driven GPIO setup and bus numbering are board-critical; note comments say drivers no longer carry defaults, so forgetting `*_set_platdata()` is a real failure mode.

## `sources/bpf-next/include/linux/platform_data/i2c-xiic.h`
Purpose: Xilinx IIC platform data for auto-adding child I2C devices when bus numbering is not known early. Key symbols: `struct xiic_i2c_platform_data { num_devices, *devices }`. Integration role is driver probe-time registration of `i2c_board_info` entries. Risks/study: `devices` points to immutable board-info data; incorrect `num_devices` or stale board info creates the wrong child topology.

## `sources/bpf-next/include/linux/platform_data/invensense_mpu6050.h`
Purpose: deprecated platform-data path for MPU6050 mounting orientation. Key symbols: `struct inv_mpu6050_platform_data { __s8 orientation[9]; }` with strict 3x3 rotation-matrix constraints in comments. Integration role is legacy non-DT orientation correction. Risks/study: comments explicitly deprecate this in favor of device-tree mounting matrices; malformed matrices silently distort sensor axes.

## `sources/bpf-next/include/linux/platform_data/iommu-omap.h`
Purpose: OMAP IOMMU platform hooks for reset, enable/idle, and power-domain constraints. Key symbols: `struct iommu_platform_data` with callback suite and `reset_name`. Depends on `platform_device.h`; integration role is bridging generic IOMMU driver logic to OMAP-specific reset/power-control code. Risks/study: callback correctness is central because the header exposes no fallback behavior.

## `sources/bpf-next/include/linux/platform_data/isl9305.h`
Purpose: board-data for ISL9305 regulator subdevices. Key symbols: regulator indices `ISL9305_DCD1..LDO2`, `ISL9305_MAX_REGULATOR`, and `struct isl9305_pdata { init_data[...] }`. Integration role is attaching per-rail `regulator_init_data` to the MFD/regulator driver. Risks/study: indexing must match hardware rails exactly; array is sized by `MAX_REGULATOR + 1`.

## `sources/bpf-next/include/linux/platform_data/itco_wdt.h`
Purpose: Intel TCO watchdog platform resources/config. Key symbols: resource indices `ICH_RES_*` and `struct itco_wdt_platform_data { name[32], version, no_reboot_use_pmc }`. Integration role is giving the watchdog driver chipset-specific versioning and PMC-based `NO_REBOOT` handling. Risks/study: wrong `version` or `no_reboot_use_pmc` changes reboot semantics.

## `sources/bpf-next/include/linux/platform_data/keypad-omap.h`
Purpose: legacy OMAP keypad platform data plus ghost-key grouping helpers. Key symbols: `struct omap_kp_platform_data`, `GROUP_SHIFT`, `GROUP_0..3`, `GROUP_MASK`, compile-time `#error` if group bits collide with `KEY_MAX`. Depends on `matrix_keypad.h`; integration role is feeding matrix geometry/keymap and optional debouncing/repeat into the old keypad driver. Risks/study: non-OMAP1 builds intentionally warn to migrate to `matrix-keypad`; group encoding depends on `KEY()` internals, so it is fragile by design.

## `sources/bpf-next/include/linux/platform_data/lcd-mipid.h`
Purpose: MIPID LCD panel platform hooks. Key symbols: test enums `mipid_test_num/result` and `struct mipid_platform_data { data_lines, backlight callbacks }` behind `__KERNEL__`. Integration role is letting panel code control/query board-specific backlight implementation. Risks/study: backlight callback contracts are implicit only; the kernel guard means userspace-visible ABI is intentionally limited to enums.

## `sources/bpf-next/include/linux/platform_data/leds-lm355x.h`
Purpose: platform constants for LM3554/LM3556 flash LED drivers. Key symbols: driver names, pin-control enums for strobe/torch/tx/ntc/pass mode, and `struct lm355x_platform_data`. Integration role is encoding board wiring of multifunction pins into register-value-like enums. Risks/study: enum values differ between LM3554 and LM3556, so mixing chip variants would misconfigure pins.

## `sources/bpf-next/include/linux/platform_data/leds-lm3642.h`
Purpose: LM3642 flash LED platform-data header. Key symbols: `LM3642_NAME`, pin-enable enums for torch/strobe/tx, and `struct lm3642_platform_data`. Integration role is static board pin policy. Risks/study: values look like literal register bits; wrong enum choice directly alters hardware control sources.

## `sources/bpf-next/include/linux/platform_data/leds-lp55xx.h`
Purpose: rich platform-data API for LP55xx multicolor LED controllers. Key symbols: clock modes, `LP55XX_MAX_GROUPED_CHAN`, `struct lp55xx_led_config`, `lp55xx_predef_pattern`, `lp8501_pwr_sel`, and `lp55xx_platform_data`. Depends on GPIO descriptors and multicolor LED core types; integration role is describing channel mapping, currents, patterns, clocking, charge-pump/power selection. Risks/study: many arrays are dimensioned by `LED_COLOR_ID_MAX`; channel/color/output mapping mistakes are easy and board-specific.

## `sources/bpf-next/include/linux/platform_data/lenovo-yoga-c630.h`
Purpose: shared EC/UCSI interface header for Lenovo Yoga C630 subdrivers. Key symbols: module/device names, EC read helpers, notifier registration, UCSI buffer-size constants, UCSI read/write/version helpers, and Lenovo EC event IDs. Integration role is a common internal API between the EC core and function drivers like UCSI and power-supply. Risks/study: fixed request/response sizes are ABI-like; event IDs are magic constants that consumers must match exactly.

## `sources/bpf-next/include/linux/platform_data/lm3630a_bl.h`
Purpose: LM3630A backlight platform configuration. Key symbols: device name, PWM and LEDA/LEDB control enums, `LM3630A_MAX_BRIGHTNESS`, and `struct lm3630a_platform_data` with labels, initial/max brightness, and PWM period/control. Integration role is static board policy for dual-bank backlight control. Risks/study: comments document valid brightness ranges but the header does not enforce them.

## `sources/bpf-next/include/linux/platform_data/lm3639_bl.h`
Purpose: LM3639 backlight/flash platform-data header. Key symbols: enums for PWM, strobe, TX pin, flash/backlight outputs, backlight mode, and `struct lm3639_platform_data` including intensity callbacks. Integration role is mixing register-style pin routing with optional external PWM intensity control. Risks/study: several enum names contain typos (`DIASBLE`, `EXPONETIAL`), so readers should trust values not spelling.

## `sources/bpf-next/include/linux/platform_data/lm8323.h`
Purpose: LM8323 keypad/PWM device configuration. Key symbols: `LM8323_KEYMAP_SIZE`, `LM8323_NUM_PWMS`, and `struct lm8323_platform_data` with debounce/active times, matrix size, repeat, keymap, PWM names, and device name. Depends on `linux/types.h`; integration role is initializing keypad mapping and optional PWM labels. Risks/study: keymap is indexed directly by chip keycode, so size assumptions matter.

## `sources/bpf-next/include/linux/platform_data/lp855x.h`
Purpose: LP855x backlight platform-data and register-value helpers across several chip variants. Key symbols: many `*_CONFIG` macros, chip/source enums, `struct lp855x_rom_data`, and `struct lp855x_platform_data`. Integration role is precomputing device-control/config register values, PWM period, initial brightness, and EEPROM patch data. Risks/study: this header mixes variant-specific register semantics heavily; incorrect `device_control`/ROM programming can brick brightness behavior.

## `sources/bpf-next/include/linux/platform_data/lp8727.h`
Purpose: LP8727 USB/charger platform data. Key symbols: charge-termination/current enums, `struct lp8727_chg_param`, and `struct lp8727_platform_data` with battery-status callbacks plus AC/USB charging params. Integration role is letting charger logic query board battery information and choose different charger profiles. Risks/study: callback return types are narrow (`u8`, `u16`), so units/ranges matter.

## `sources/bpf-next/include/linux/platform_data/lp8755.h`
Purpose: LP8755 regulator PMU platform-data header. Key symbols: driver name, regulator event aliases, buck index enum, multiphase config enum, and `struct lp8755_platform_data { mphase, buck_data[] }`. Depends on `regulator/consumer.h`; integration role is defining multiphase buck topology and per-buck init data. Risks/study: comments mention “buck0~6” but enum ends at `BUCK5`, so readers should follow the enum/constants, not prose.

## `sources/bpf-next/include/linux/platform_data/ltc4245.h`
Purpose: minimal platform-data for LTC4245 hwmon chip. Key symbol: `struct ltc4245_platform_data { bool use_extra_gpios; }`. Integration role is toggling optional GPIO-related behavior. Risks/study: sparse API suggests driver behavior hinges on a single board quirk.

## `sources/bpf-next/include/linux/platform_data/lv5207lp.h`
Purpose: LV5207LP LED driver platform data. Key symbols: `struct lv5207lp_platform_data { struct device *dev, max_value, def_value }`. Integration role is carrying default and maximum brightness-like values plus parent device context. Risks/study: embedding `struct device *` in platform data couples lifetime and ownership assumptions.

## `sources/bpf-next/include/linux/platform_data/max197.h`
Purpose: callback-based MAX197 ADC connectivity shim. Key symbol: `struct max197_platform_data { int (*convert)(u8 ctrl); }`. Integration role is offloading actual conversion trigger/data retrieval to board-specific glue. Risks/study: the driver fully trusts the callback for protocol timing and error handling.

## `sources/bpf-next/include/linux/platform_data/max3421-hcd.h`
Purpose: MAX3421E USB host controller auxiliary GPIO mapping. Key symbols: `struct max3421_hcd_platform_data { vbus_gpout, vbus_active_level }`. Integration role is telling the HCD which GP output drives VBUS. Risks/study: value `0` means “unused”, so pin numbering semantics matter.

## `sources/bpf-next/include/linux/platform_data/max732x.h`
Purpose: simple platform-data for MAX732x GPIO expander. Key symbol: `struct max732x_platform_data { gpio_base; }`. Integration role is legacy static GPIO numbering. Risks/study: fixed `gpio_base` is legacy and conflicts with descriptor-based GPIO models.

## `sources/bpf-next/include/linux/platform_data/mdio-bcm-unimac.h`
Purpose: Broadcom UniMAC MDIO bus platform data. Key symbols: `struct unimac_mdio_pdata { phy_mask, wait_func, wait_func_data, bus_name, clk }` and driver name macro. Integration role is supplying PHY scan mask, custom wait primitive, naming, and clock handle. Risks/study: `wait_func` is opaque and timing-sensitive; `phy_mask` directly affects bus enumeration.

## `sources/bpf-next/include/linux/platform_data/media/camera-pxa.h`
Purpose: PXA camera interface board-data header. Key symbols: many `PXA_CAMERA_*` flag bits, `struct pxacamera_platform_data { flags, mclk_10khz, sensor_i2c_adapter_id, sensor_i2c_address }`, and `pxa_set_camera_info()`. Integration role is wiring sensor location, master clock, and signal polarity/data-width flags into the PXA camera driver. Risks/study: this is legacy arch hook style; flag composition encodes multiple bus characteristics in one field.

## `sources/bpf-next/include/linux/platform_data/media/mmp-camera.h`
Purpose: Marvell MMP camera platform configuration. Key symbols: `enum dphy3_algo`, `struct mmp_camera_platform_data` with V4L2 bus type, MCLK source/divider, DPHY tuning array, and lane counts. Depends on `v4l2-mediabus.h`; integration role is selecting DVP vs MIPI CSI configuration for the controller. Risks/study: lane and DPHY fields are tightly hardware-specific; lane `0` meaning DVP mode is a key study note.

## `sources/bpf-next/include/linux/platform_data/media/si4713.h`
Purpose: Si4713 FM transmitter board data and private ioctl ABI. Key symbols: fixed I2C addresses, `struct si4713_platform_data`, `struct si4713_rnl`, and `SI4713_IOC_MEASURE_RNL`. Integration role is minor platform tagging plus a user-kernel ioctl contract for received noise level measurements. Risks/study: the ioctl struct is ABI-sensitive; reserved fields must be zeroed by userspace per comments.

## `sources/bpf-next/include/linux/platform_data/media/timb_radio.h`
Purpose: Timberdale radio platform data. Key symbols: `struct timb_radio_platform_data { i2c_adapter, *tuner, *dsp }`. Depends on `linux/i2c.h`; integration role is pointing the radio driver at tuner/DSP child devices on a chosen I2C adapter. Risks/study: child `i2c_board_info` ownership and lifetime are external.

## `sources/bpf-next/include/linux/platform_data/media/timb_video.h`
Purpose: Timberdale video driver platform description. Key symbols: `dma_channel`, `i2c_adapter`, and nested encoder `{ module_name, *info }`. Integration role is binding the capture engine to a DMA channel and an encoder child on I2C. Risks/study: module-name and board-info must stay consistent with actual encoder driver expectations.

## `sources/bpf-next/include/linux/platform_data/mfd-mcp-sa11x0.h`
Purpose: SA11x0 MCP MFD platform data. Key symbols: `struct mcp_plat_data { mccr0, mccr1, sclk_rate, codec_pdata }`. Integration role is seeding controller register defaults and passing opaque codec-specific data onward. Risks/study: `codec_pdata` is untyped and relies on out-of-band agreement.

## `sources/bpf-next/include/linux/platform_data/microchip-ksz.h`
Purpose: platform-data contract for Microchip KSZ/LAN DSA switches. Key symbols: `enum ksz_chip_id` covering many switch IDs and `struct ksz_platform_data { struct dsa_chip_data cd; u32 chip_id; }`. Depends on `platform_data/dsa.h`; integration role is legacy switch registration where `cd` must be first for DSA helpers. Risks/study: first-member layout is explicitly relied on; wrong `chip_id` changes driver variant logic.

## `sources/bpf-next/include/linux/platform_data/mipi-i3c-hci.h`
Purpose: platform-dependent base-register handoff for `mipi_i3c_hci`. Key symbol: `struct mipi_i3c_hci_platform_data { void __iomem *base_regs; }`. Integration role is supporting multi-bus instances via alternate register-set bases. Risks/study: `__iomem` pointer lifetime/mapping must already be valid.

## `sources/bpf-next/include/linux/platform_data/mlxcpld.h`
Purpose: Mellanox CPLD I2C mux platform data. Key symbols: `struct mlxcpld_mux_plat_data` with channel IDs, adapter count, select-register address/size, opaque handle, and `completion_notify`. Integration role is instantiating CPLD-backed mux adapters and notifying platform code when done. Risks/study: callback receives parent and adapter array; registration order and channel numbering are board topology-critical.

## `sources/bpf-next/include/linux/platform_data/mlxreg.h`
Purpose: large shared platform-data API for Mellanox register-driven hotplug, watchdog, and misc CPLD features. Key symbols: watchdog/hotplug enums, notifier/device/core/item/platform structs, extensive register/mask metadata, and completion callbacks. Integration role is a schema for declarative platform descriptions consumed by mlxreg drivers. Risks/study: many structs mix static topology with dynamic handles; several fields are overloaded by feature type, so tracing real driver consumers is essential.

## `sources/bpf-next/include/linux/platform_data/mmc-davinci.h`
Purpose: DaVinci MMC board configuration. Key symbols: `struct davinci_mmc_config` with CD/RO/power callbacks, bus width, max freq, capabilities, SG segment count, plus `davinci_setup_mmc()` and controller-version enum. Depends on `mmc/host.h`; integration role is old-style board registration of slot capabilities and power hooks. Risks/study: comments note `get_cd()/get_wp()` may sleep; `wires==0` meaning 4-bit is a non-obvious default.

## `sources/bpf-next/include/linux/platform_data/mmc-esdhc-mcf.h`
Purpose: ColdFire eSDHC platform data. Key symbols: `enum cd_types` and `struct mcf_esdhc_platform_data { max_bus_width, cd_type }`. Integration role is minimal card-detect/topology setup. Risks/study: `cd_type` constants encode both “no card-detect” and “permanently wired”, which differ functionally.

## `sources/bpf-next/include/linux/platform_data/mmc-mxcmmc.h`
Purpose: i.MX MMC/SD slot board hooks. Key symbols: `struct imxmmc_platform_data` with RO callback, init/exit detection hooks, OCR mask, `setpower`, and `dat3_card_detect`. Depends on IRQ and MMC headers. Integration role is giving the host driver slot electrical capabilities and a card-detect interrupt plumbing path. Risks/study: callback return conventions are documented in comments and need exact adherence.

## `sources/bpf-next/include/linux/platform_data/mmc-omap.h`
Purpose: comprehensive OMAP MMC platform-data definition for up to two slots per controller. Key symbols: `OMAP_MMC_MAX_SLOTS`, `struct omap_mmc_platform_data`, nested `slot_data` with many capability/quirk bits, GPIOs, regulator callbacks, card-detect, cover-state, and `omap_mmc_notify_cover_event()`. Integration role is legacy non-DT description of controller+slot wiring, PM behavior, and board-specific power sequencing. Risks/study: this is dense and historically layered; many booleans affect suspend/poweroff semantics, so slot-level fields must be read carefully.

## `sources/bpf-next/include/linux/platform_data/mmc-pxamci.h`
Purpose: PXA MCI platform data. Key symbols: `struct pxamci_platform_data` with OCR mask, detect delay, init/get_ro/setpower/exit callbacks, RO inversion flag, and `pxa*_set_mci*_info()` helpers. Integration role is board-level provisioning of slot callbacks and optional extra properties. Risks/study: delayed detect after IRQ is an explicit debouncing/timing parameter.

## `sources/bpf-next/include/linux/platform_data/mmc-sdhci-s3c.h`
Purpose: Samsung SDHCI platform data. Key symbols: `enum cd_types`, `struct s3c_sdhci_platdata` with width/capabilities/pm caps, external card-detect init-cleanup hooks, GPIO CD settings, and `cfg_gpio`. Integration role is telling the sdhci-s3c driver how card-detect and pinmux are wired. Risks/study: external-CD mode requires callback infrastructure with a driver-supplied notifier, so lifecycle mismatches are possible.

## `sources/bpf-next/include/linux/platform_data/mmp_dma.h`
Purpose: Marvell MMP DMA controller platform data. Key symbols: `struct mmp_dma_platdata { dma_channels, nb_requestors, slave_map_cnt, *slave_map }`. Integration role is sizing the DMA engine and wiring static slave mappings. Risks/study: requestor count and map count must align with actual controller topology.

## `sources/bpf-next/include/linux/platform_data/mtd-nand-omap2.h`
Purpose: OMAP2 NAND/GPMC platform definitions, including ECC mode enums and register map description. Key symbols: `enum nand_io`, `enum omap_ecc`, `struct gpmc_nand_regs`, `omap_nand_ids[]`. Depends on MTD partitions, OF device IDs, and `__iomem` pointers; integration role is describing GPMC register locations/ECC strategy and providing match-table entries. Risks/study: ECC mode selection is critical for data layout/compatibility; the static `of_device_id` in a header is unusual and can create duplicate definitions if misused.

## `sources/bpf-next/include/linux/platform_data/mtd-nand-pxa3xx.h`
Purpose: PXA3xx NAND platform data. Key symbols: `struct pxa3xx_nand_platform_data { keep_config, flash_bbt, ecc_strength, ecc_step_size, *parts, nr_parts }` and `pxa3xx_set_nand_info()`. Integration role is carrying legacy partitioning and ECC policy into the NAND driver. Risks/study: comments note platform-data users historically assume one chip-select only.

## `sources/bpf-next/include/linux/platform_data/mtd-orion_nand.h`
Purpose: Orion bus-attached NAND board data. Key symbols: `struct orion_nand_data { *parts, nr_parts, ale, cle, width, chip_delay }`. Integration role is mapping NAND control lines to address bits and setting partition/topology info. Risks/study: ALE/CLE line numbers are hardware-specific and essential to correct access.

## `sources/bpf-next/include/linux/platform_data/mv88e6xxx.h`
Purpose: Marvell DSA switch platform data. Key symbols: `struct dsa_mv88e6xxx_pdata` with first-member `dsa_chip_data`, `compatible`, `enabled_ports`, `netdev`, `eeprom_len`, `irq`. Integration role is legacy switch instantiation and CPU/netdev association. Risks/study: first-member layout is relied on by `dsa_register_switch()`.

## `sources/bpf-next/include/linux/platform_data/mv_usb.h`
Purpose: Marvell USB controller board-data API. Key symbols: OTG/host mode enums, VBUS levels, `struct mv_usb_addon_irq`, and `struct mv_usb_platform_data` with ID/VBUS IRQ hooks, OTG flags, PHY init/deinit, and VBUS control. Integration role is bridging controller code to board-specific PHY/VBUS/ID-pin handling. Risks/study: bitfield flags and callback timing likely affect OTG state-machine correctness.

## `sources/bpf-next/include/linux/platform_data/net-cw1200.h`
Purpose: CW1200 Wi-Fi platform data for SPI and SDIO variants. Key symbols: `cw1200_platform_data_spi`, `cw1200_platform_data_sdio`, lengthy usage examples, and `cw1200_sdio_set_platform_data()`. Integration role is board-provided power/clock control, MAC address, firmware data file, IRQ, and reference clock. Risks/study: examples are valuable because the API is otherwise implicit; `ref_clk` is marked required in both modes.

## `sources/bpf-next/include/linux/platform_data/omap-twl4030.h`
Purpose: OMAP + TWL4030 ASoC machine-data header. Key symbols: channel-select flags `LEFT/RIGHT` and `struct omap_tw4030_pdata` describing voice port hookup and connected audio endpoints/mics/line-in. Integration role is telling the machine driver which codec pins/routes are physically populated. Risks/study: `custom_routing` gates interpretation of many flags.

## `sources/bpf-next/include/linux/platform_data/omap-wd-timer.h`
Purpose: OMAP watchdog integration hook for reset-cause reporting. Key symbols: `OMAP_MPU_WD_RST_SRC_ID_SHIFT` and `struct omap_wd_timer_platform_data { read_reset_sources }`. Integration role is normalizing SoC reset-source bits into what the watchdog driver expects. Risks/study: comments point to an architecture-specific standard format, so callback output must match that contract exactly.

## `sources/bpf-next/include/linux/platform_data/omap1_bl.h`
Purpose: minimal OMAP1 backlight config. Key symbol: `struct omap_backlight_config { default_intensity; }`. Integration role is passing the initial brightness to a simple backlight driver. Risks/study: no range validation or other policy fields exist.

## `sources/bpf-next/include/linux/platform_data/omapdss.h`
Purpose: OMAP DSS board-data header. Key symbols: `enum omapdss_version` and `struct omap_dss_board_info` with DSI pad enable/disable and minimum bus-throughput callback. Integration role is giving DSS/display code SoC versioning plus board hooks for DSI lane pads and bandwidth constraints. Risks/study: version enum spans silicon revisions, so consumers likely branch on subtle hardware differences.

## `sources/bpf-next/include/linux/platform_data/pca953x.h`
Purpose: PCA953x GPIO expander platform data. Key symbols: `struct pca953x_platform_data { gpio_base, irq_base }`. Depends on `types.h`/`i2c.h`; integration role is legacy static numbering for GPIOs and interrupts. Risks/study: both base-number fields are legacy constructs and brittle in modern dynamic systems.

## `sources/bpf-next/include/linux/platform_data/phy-da8xx-usb.h`
Purpose: DA8xx USB PHY platform data. Key symbol: `struct da8xx_usb_phy_platform_data { struct regmap *cfgchip; }`. Depends on `regmap.h`; integration role is handing the PHY driver its CFGCHIP syscon. Risks/study: correctness depends entirely on the provided regmap targeting the right syscon block.

## `sources/bpf-next/include/linux/platform_data/pic32.h`
Purpose: PIC32 SoC register-offset/base-address helper header. Key symbols: `PIC32_CLR/SET/INV`, many `PIC32_BASE_*` constants, and conditional `pic32_syskey_unlock()` debug wrapper. Integration role is shared low-level register-address computation and protected-register unlock sequencing. Risks/study: the unlock macro compiles to no-op on non-PIC32 `COMPILE_TEST`, so code using it must tolerate that.

## `sources/bpf-next/include/linux/platform_data/pinctrl-single.h`
Purpose: tiny platform-data shim for pinctrl-single legacy wake IRQ handling. Key symbol: `struct pcs_pdata { irq, rearm }`. Integration role is supplying optional wake interrupt and SoC-specific rearm callback, mostly for non-DT legacy OMAP dependencies. Risks/study: header comment explicitly says DT should provide this elsewhere.

## `sources/bpf-next/include/linux/platform_data/pm33xx.h`
Purpose: AM33xx/43xx PM platform-data and SRAM-interface definitions. Key symbols: `WFI_FLAG_*`, `struct am33xx_pm_sram_addr`, `am33xx_pm_platform_data`, packed/aligned SRAM data structs. Depends on `kbuild.h`/`types.h`; integration role is a contract between C PM code and SRAM/assembly suspend paths. Risks/study: packed/aligned layouts are ABI-critical with assembly (`sleep33xx.S`/`sleep43xx.S` per comments); function-pointer callbacks coordinate the entire suspend flow.

## `sources/bpf-next/include/linux/platform_data/pxa2xx_udc.h`
Purpose: PXA2xx USB gadget machine-info header. Key symbols: `struct pxa2xx_udc_mach_info`, command IDs `CONNECT`/`DISCONNECT`, GPIO pullup fields, and conditional `pxa27x_clear_otgph()`. Integration role is abstracting host-connect detection and D+ pullup control. Risks/study: comments distinguish sane VBUS-IRQ boards from older weird hardware; wrong pullup polarity breaks enumeration.

## `sources/bpf-next/include/linux/platform_data/pxa_sdhci.h`
Purpose: PXA SDHCI platform-data header. Key symbols: `PXA_FLAG_*`, `struct sdhci_pxa_platdata` with delay tuning, max speed, caps, quirks, and PM caps. Integration role is encoding PXA/MMP clock-delay and slot wiring requirements for the SDHCI driver. Risks/study: `clk_delay_*` semantics differ across SoCs, explicitly called out in comments.

## `sources/bpf-next/include/linux/platform_data/regulator-haptic.h`
Purpose: platform data for a regulator-backed haptic device. Key symbol: `struct regulator_haptic_data { max_volt, min_volt }`. Integration role is constraining motor drive voltage range. Risks/study: comment says units are microvolts; sparse API leaves sequencing/current behavior elsewhere.

## `sources/bpf-next/include/linux/platform_data/s3c-hsotg.h`
Purpose: Samsung wrapper platform data for DWC2 HSOTG. Key symbols: `enum dwc2_hsotg_dmamode`, `struct dwc2_hsotg_plat { dma, is_osc, phy_type, phy_init, phy_exit }`, and `dwc2_hsotg_set_platdata()`. Integration role is selecting DMA policy and external PHY bringup/teardown. Risks/study: `phy_type` is an untyped int here, so consumers must know the expected encoding.

## `sources/bpf-next/include/linux/platform_data/sa11x0-serial.h`
Purpose: SA1100 serial low-level machine hooks. Key symbols: `struct sa1100_port_fns` and registration helpers with stubbed no-op fallbacks when `CONFIG_SERIAL_SA1100` is off. Integration role is early boot board registration of UART modem-control/PM behavior. Risks/study: this is intentionally temporary boot-time registration state.

## `sources/bpf-next/include/linux/platform_data/sc18is602.h`
Purpose: platform data for SC18IS602/603 bridge. Key symbol: `struct sc18is602_platform_data { u32 clock_frequency; }`. Integration role is conveying oscillator frequency to the driver. Risks/study: comment names SC18IS603 specifically, so verify chip variant expectations when reading users.

## `sources/bpf-next/include/linux/platform_data/sdhci-pic32.h`
Purpose: PIC32 SDHCI DMA threshold setup hook. Key symbol: `struct pic32_sdhci_platform_data { int (*setup_dma)(u32 rfifo, u32 wfifo); }`. Integration role is offloading FIFO threshold programming to platform code. Risks/study: callback return semantics are undocumented in-header.

## `sources/bpf-next/include/linux/platform_data/serial-omap.h`
Purpose: OMAP UART platform-data header. Key symbols: driver/TTY names and `struct omap_uart_port_info` with DMA settings, clock rate, flags, autosuspend timing, context-loss callback, and wakeup control callback. Integration role is parameterizing each UART port instance for DMA and PM. Risks/study: DMA RX timeout/poll parameters materially change behavior and should be traced into the driver.

## `sources/bpf-next/include/linux/platform_data/serial-sccnxp.h`
Purpose: platform data and line-mapping macros for NXP SCCNXP UARTs. Key symbols: line/signal constants, `MCTRL_SIG(sig, line)`, detailed example, and `struct sccnxp_pdata { reg_shift, mctrl_cfg[], poll_time_us }`. Integration role is defining modem-control signal routing and register spacing for a board. Risks/study: signal-to-line mappings are encoded by shifting into one `u32`; verify width assumptions.

## `sources/bpf-next/include/linux/platform_data/sgi-w1.h`
Purpose: SGI one-wire IP platform ID container. Key symbol: `struct sgi_w1_platform_data { char dev_id[64]; }`. Integration role is tagging instances with a device identifier string. Risks/study: fixed-size string buffer implies truncation concerns outside this header.

## `sources/bpf-next/include/linux/platform_data/sh_mmcif.h`
Purpose: Renesas SH MMCIF platform data plus substantial inline boot-read helpers and register definitions. Key symbols: `struct sh_mmcif_plat_data`, many register offsets/bit macros, and inline functions `sh_mmcif_{readl,writel,boot_*}`. Integration role is both configuring the full driver and exposing a tiny polled bootloader-like read path for eMMC blocks. Risks/study: this header contains real implementation logic, including busy-wait loops and hard-coded command words, so it is ABI/tooling relevant beyond pure declarations.

## `sources/bpf-next/include/linux/platform_data/shmob_drm.h`
Purpose: SH Mobile DRM platform-data header. Key symbols: `enum shmob_drm_clk_source`, panel/interface structs, and `struct shmob_drm_platform_data`. Depends on `videomode.h`; integration role is describing panel timing, bus format, divider, and clock source for the display pipeline. Risks/study: `bus_fmt` uses media-bus constants but is stored as plain `unsigned int`.

## `sources/bpf-next/include/linux/platform_data/shtc1.h`
Purpose: SHTC1 humidity/temperature sensor platform-data header. Key symbols: `struct shtc1_platform_data { blocking_io, high_precision }`. Integration role is selecting I/O and precision policy. Risks/study: tiny API suggests mostly runtime behavior toggles, not hardware topology.

## `sources/bpf-next/include/linux/platform_data/si5351.h`
Purpose: rich platform-data API for Si5351 clock generator setup. Key symbols: enums for PLL source, multisynth source, clkout source, drive strength, disable state; `struct si5351_clkout_config`; `struct si5351_platform_data`. Integration role is expressing initial clock tree and output policies without DT. Risks/study: comments distinguish “default/do not change EEPROM config” from explicit programming, so omission vs zero-value semantics matter.

## `sources/bpf-next/include/linux/platform_data/simplefb.h`
Purpose: simple-framebuffer platform-data and format catalog. Key symbols: `SIMPLEFB_FORMATS`, `struct simplefb_format`, and `struct simplefb_platform_data { width, height, stride, format }`. Depends on DRM fourcc and fb bitfields; integration role is letting arch boot code create a simplefb device without DT, with memory carried separately as a resource. Risks/study: `format` is string-based and must match one of the known format names.

## `sources/bpf-next/include/linux/platform_data/spi-mt65xx.h`
Purpose: MediaTek SPI per-chip configuration. Key symbols: `struct mtk_chip_config { sample_sel, tick_delay }`. Integration role is board-specific timing tuning for individual SPI devices. Risks/study: two raw `u32` knobs imply direct hardware timing values with no validation here.

## `sources/bpf-next/include/linux/platform_data/spi-omap2-mcspi.h`
Purpose: OMAP McSPI controller/device platform data. Key symbols: register offset macro, pin-direction constants, `struct omap2_mcspi_platform_config`, and `struct omap2_mcspi_device_config { turbo_mode }`. Integration role is setting controller-wide chip-select count/register offset/pin dir and per-device turbo mode. Risks/study: `pin_dir` meaning is encoded as a single bit; register offset differs on OMAP4.

## `sources/bpf-next/include/linux/platform_data/spi-s3c64xx.h`
Purpose: Samsung S3C64xx SPI controller platform-data API. Key symbols: `s3c64xx_spi_csinfo`, `s3c64xx_spi_info`, platform-data setter/cfg externs, and `s3c64xx_spi0_pdata`. Integration role is configuring clock source, CS count, GPIO mux, optional polling, and per-slave feedback delay. Risks/study: comments show `controller_data` points at per-chipselect info, so per-device and per-controller data are split.

## `sources/bpf-next/include/linux/platform_data/st_sensors_pdata.h`
Purpose: common platform-data for ST sensors. Key symbols: `struct st_sensors_platform_data { drdy_int_pin, open_drain, spi_3wire, pullups, wakeup_source }`. Integration role is selecting interrupt pin routing and bus electrical mode. Risks/study: applicability varies by sensor family, called out in comments.

## `sources/bpf-next/include/linux/platform_data/tda9950.h`
Purpose: glue-layer callbacks for TDA9950 integration. Key symbols: `struct tda9950_glue { parent, irq_flags, data, init/exit/open/release }`. Integration role is abstracting bus/IRQ/lifecycle operations from the core driver. Risks/study: all state is opaque `void *data`; no ownership contract is expressed here.

## `sources/bpf-next/include/linux/platform_data/ti-prm.h`
Purpose: TI PRM platform data for clockdomain control. Key symbols: `struct ti_prm_platform_data` with deny/allow idle callbacks and `clkdm_lookup`. Integration role is bridging PRM logic to clockdomain framework helpers. Risks/study: the API is small but sits on power-management critical paths.

## `sources/bpf-next/include/linux/platform_data/ti-sysc.h`
Purpose: major TI sysc platform-data/capabilities schema for interconnect target modules. Key symbols: module-type enum, `ti_sysc_cookie`, `sysc_regbits`, many quirk bits, `sysc_capabilities`, `sysc_config`, `ti_sysc_module_data`, `ti_sysc_platform_data`. Integration role is translating DT/module data into hwmod-like reset/idle/clockdomain operations. Risks/study: this header encodes a large hardware-quirk taxonomy; several fields are signed offsets where `-ENODEV` can mean “absent,” which is unusual and worth tracking.

## `sources/bpf-next/include/linux/platform_data/tmio.h`
Purpose: TMIO MMC platform flags/data. Key symbols: numerous `TMIO_MMC_*` capability flags and `struct tmio_mmc_data` with DMA-private pointers, clock, capabilities, OCR mask, DMA offset, max block/segs. Integration role is parameterizing variant-specific TMIO/MMC host behavior. Risks/study: flags encode subtle controller-generation differences; reading driver consumers is necessary to know which are mandatory vs opportunistic.

## `sources/bpf-next/include/linux/platform_data/tps68470.h`
Purpose: TPS68470 PMIC platform data for regulators and clock consumers. Key symbols: regulator enum, `tps68470_regulator_platform_data`, `tps68470_clk_consumer`, and flexible-array `tps68470_clk_platform_data`. Integration role is binding per-rail regulator init data and declaring clock consumers. Risks/study: flexible-array struct requires careful allocation sizing.

## `sources/bpf-next/include/linux/platform_data/tsc2007.h`
Purpose: TSC2007 touchscreen platform-data header. Key symbols: `struct tsc2007_platform_data` with model, plate resistance, max resistance, poll period, fuzz factors, and pen/platform callbacks. Integration role is calibrating raw resistive-touch sampling and hooking platform IRQ setup/clear logic. Risks/study: `x_plate_ohms` must be non-zero per comment; units vary across fields.

## `sources/bpf-next/include/linux/platform_data/tsl2772.h`
Purpose: TSL2772 ambient-light/proximity sensor defaults and calibration tables. Key symbols: `struct tsl2772_lux`, table-size macros, diode/power constants, `struct tsl2772_settings`, and `struct tsl2772_platform_data`. Integration role is packaging platform-specific lux coefficients and power-on default sensor settings. Risks/study: comments are detailed and effectively define the tuning ABI; many integer fields have hardware-unit semantics.

## `sources/bpf-next/include/linux/platform_data/txx9/ndfmc.h`
Purpose: Toshiba TXx9 NAND flash controller platform data. Key symbols: `NDFMC_PLAT_FLAG_*`, `struct txx9ndfmc_platform_data`, and `txxx9_ndfmc_init()`. Integration role is passing timing, channel masks, and width/write-protect configuration into controller init. Risks/study: multiple bitmasks (`ch_mask`, `wp_mask`, `wide_mask`) must align with per-channel hardware.

## `sources/bpf-next/include/linux/platform_data/uio_dmem_genirq.h`
Purpose: platform data for `uio_dmem_genirq`. Key symbols: `struct uio_dmem_genirq_pdata { struct uio_info uioinfo, *dynamic_region_sizes, num_dynamic_regions }`. Integration role is embedding a base `uio_info` plus dynamic memory-region sizing for userspace I/O devices. Risks/study: the platform data directly contains `uio_info`, so field initialization completeness matters.

## `sources/bpf-next/include/linux/platform_data/usb-ehci-orion.h`
Purpose: Orion EHCI PHY-version tagging. Key symbols: `enum orion_ehci_phy_ver` and `struct orion_ehci_data { phy_version; }`. Integration role is selecting PHY handling variant for the EHCI controller. Risks/study: enum includes `NA`, so callers may explicitly signal no PHY support.

## `sources/bpf-next/include/linux/platform_data/usb-musb-ux500.h`
Purpose: Ux500 MUSB board-data API. Key symbols: `UX500_MUSB_DMA_NUM_RX_TX_CHANNELS`, `struct ux500_musb_board_data` with DMA param arrays and filter callback, plus `ux500_add_usb()`. Depends on DMAengine; integration role is registering an MUSB instance with DMA channel filtering and per-direction DMA parameters. Risks/study: helper takes raw base/IRQ and DMA config arrays, so legacy board code owns resource correctness.

## `sources/bpf-next/include/linux/platform_data/usb-ohci-pxa27x.h`
Purpose: PXA27x OHCI platform data. Key symbols: `struct pxaohci_platform_data` with init/exit, many flag bits for ports/polarity/OC mode, power-on delay, port mode, power budget, and `pxa_set_ohci_info()`. Integration role is configuring root-port power/OC wiring and initialization policy. Risks/study: several flags interact (`POWER_SENSE_LOW`, `POWER_CONTROL_LOW`, `OC_MODE_*`), so polarity errors are easy.

## `sources/bpf-next/include/linux/platform_data/usb-ohci-s3c2410.h`
Purpose: Samsung OHCI host-port platform data. Key symbols: `S3C_HCDFLG_USED`, `struct s3c2410_hcd_port`, `struct s3c2410_hcd_info`, helper `s3c2410_usb_report_oc()`, and `s3c_ohci_set_platdata()`. Integration role is conveying per-port power and overcurrent handling callbacks to the OHCI glue. Risks/study: `report_oc` is optional and wrapped safely; per-port state fields are mutable runtime state, not just config.

## `sources/bpf-next/include/linux/platform_data/usb-omap.h`
Purpose: OMAP USB platform-data header spanning TLL, EHCI, OHCI, USBHS wrapper, and MUSB. Key symbols: `enum usbhs_omap_port_mode`, several platform-data structs for TLL/EHCI/OHCI/USBHS, and `struct omap_musb_board_data` plus `enum musb_interface`. Integration role is legacy board description of per-port PHY/TLL/HSIC mode, reset GPIOs, regulators, and MUSB transceiver behavior. Risks/study: many structs duplicate overlapping fields; ensure which layer owns `port_mode` and reset/regulator arrays.

## `sources/bpf-next/include/linux/platform_data/usb-omap1.h`
Purpose: OMAP1 USB board configuration. Key symbols: `struct omap_usb_config` with host/device/OTG registration bits, extcon, HMC mode, remote-wakeup capability, pin counts per port, child platform-device pointers, and many init/power callbacks. Integration role is classic board-file wiring for OMAP1 USB roles and transceiver setup. Risks/study: port numbering and `pins[]` encoding are compact and easy to misuse.

## `sources/bpf-next/include/linux/platform_data/usb3503.h`
Purpose: USB3503 hub platform-data header. Key symbols: I2C name, `USB3503_OFF_PORT*` mask bits, mode enum, and `struct usb3503_platform_data { initial_mode, port_off_mask }`. Integration role is defining the hub’s starting mode and disabled downstream ports. Risks/study: mode and port mask together determine visible topology.

## `sources/bpf-next/include/linux/platform_data/video-ep93xx.h`
Purpose: EP93xx framebuffer machine data. Key symbols: many `EP93XXFB_*` flag bits, `EP93XXFB_ENABLE` convenience mask, and `struct ep93xxfb_mach_info` with setup/teardown/blank callbacks. Integration role is driving panel signal polarity/interface mode and optional board power hooks. Risks/study: flags encode timing/polarity and memory chip-select choice, so they are hardware-register-near.

## `sources/bpf-next/include/linux/platform_data/video-pxafb.h`
Purpose: large PXA framebuffer machine-data header for parallel and smart-panel LCDs. Key symbols: numerous `LCD_*` connection/timing macros, `struct pxafb_mode_info`, `struct pxafb_mach_info`, smart-panel command macros, and optional smart-panel queue/flush APIs. Depends on `fb.h`; integration role is fully specifying display timings, bus type, controller registers, memory size, and backlight/LCD power callbacks. Risks/study: this header contains both configuration schema and userspace-visible-style command encodings for smart panels, so it is central to legacy PXA display bringup.

## `sources/bpf-next/include/linux/platform_data/video_s3c.h`
Purpose: Samsung framebuffer platform data. Key symbols: `S3C_FB_MAX_WIN`, `struct s3c_fb_pd_win`, and `struct s3c_fb_platdata` with GPIO setup, per-window configs, timing, `vidcon0/1`. Integration role is defining window geometry/capabilities and base display timing for the S3C framebuffer driver. Risks/study: `win[]` permits NULL for unused windows; max array size intentionally targets the superset of hardware.

## `sources/bpf-next/include/linux/platform_data/voltage-omap.h`
Purpose: OMAP voltage-domain metadata and lookup helpers. Key symbols: `struct omap_volt_data` with nominal voltage and SmartReflex/VP tuning values, `voltdm_lookup()`, `voltdm_get_voltage()`, `omap_voltage_get_voltdata()`. Integration role is exposing voltage-domain tables and lookup APIs to OMAP PM code. Risks/study: comments tie values to OPP-specific error-min/gain parameters, so data correctness affects DVFS stability.

## `sources/bpf-next/include/linux/platform_data/wilco-ec.h`
Purpose: substantial shared API for ChromeOS Wilco EC mailbox/property/sysfs/LED support. Key symbols: EC mailbox sizes/flags, `struct wilco_ec_device`, packed request/response structs, message/property enums and structs, and many helper prototypes. Depends on mutexes/resources/platform devices. Integration role is the common contract between the Wilco EC core and its subdrivers, including a mailbox message ABI. Risks/study: packed layouts and buffer-size constants are protocol-critical; the header also defines child platform devices owned by the core.

## `sources/bpf-next/include/linux/platform_data/wiznet.h`
Purpose: WIZnet Ethernet platform data and bus-size macros. Key symbols: `struct wiznet_platform_data { link_gpio, mac_addr }`, configurable `CONFIG_WIZNET_BUS_SHIFT`, and direct-bus size macros. Integration role is wiring link GPIO/MAC address and adapting bus window sizes to board address-shift configuration. Risks/study: `CONFIG_WIZNET_BUS_SHIFT` changes MMIO aperture size macros globally.

## `sources/bpf-next/include/linux/platform_data/wkup_m3.h`
Purpose: TI wakeup-M3 remoteproc reset hooks. Key symbols: `struct wkup_m3_platform_data { reset_name, assert_reset, deassert_reset }`. Integration role is letting the remoteproc driver use SoC-specific reset-controller glue. Risks/study: reset naming must match the platform’s reset provider conventions.

## `sources/bpf-next/include/linux/platform_data/x86/amd-fch.h`
Purpose: AMD FCH PM-base/register-offset constants. Key symbols: `FCH_PM_BASE`, `FCH_PM_DECODEEN`, `FCH_PM_DECODEEN_SMBUS0SEL`, scratch and reset-status offsets. Integration role is a shared low-level register map for x86 AMD platform code. Risks/study: pure constants, but these are hardware ABI values.

## `sources/bpf-next/include/linux/platform_data/x86/apple.h`
Purpose: one-bit platform identification for x86 Apple machines. Key symbol: `extern bool x86_apple_machine` with non-x86 fallback `false`. Integration role is allowing generic code to branch on Apple hardware presence. Risks/study: this is compile-time gated and intentionally trivial.

## `sources/bpf-next/include/linux/platform_data/x86/asus-wmi.h`
Purpose: large shared API/constant header for ASUS WMI functionality. Key symbols: management GUID/UID, many method IDs and device IDs, DSTS masks, `asus_ally_mcu_hack`/`asus_hid_listener`/`asus_hid_event`, and conditional helper prototypes/stubs. Integration role is a central enumeration of ASUS ACPI/WMI device/function identifiers plus cross-driver hooks. Risks/study: the huge magic-number catalog is effectively an internal ABI; disabled-config stubs uniformly return `-ENODEV`.

## `sources/bpf-next/include/linux/platform_data/x86/clk-lpss.h`
Purpose: Intel LPSS clock registration interface. Key symbols: `struct lpss_clk_data { name, *clk }` and `lpss_atom_clk_init()`. Integration role is setting up LPSS clocks for Atom platforms. Risks/study: tiny header; actual semantics live in implementation.

## `sources/bpf-next/include/linux/platform_data/x86/clk-pmc-atom.h`
Purpose: Intel BayTrail/CherryTrail PMC platform clock configuration. Key symbols: `struct pmc_clk` and `struct pmc_clk_data { base, *clks, critical }`. Integration role is describing PMC-controlled clocks, frequencies, parents, MMIO base, and whether firmware-enabled clocks must stay critical. Risks/study: supported frequencies are restricted by comments.

## `sources/bpf-next/include/linux/platform_data/x86/int3472.h`
Purpose: major shared header for Intel INT3472 ACPI camera-sensor PM/power wiring, especially discrete designs. Key symbols: GPIO-type constants, sizing macros, helper macros for regulators/container_of, CLDB/quirks/regulator/clock/LED/discrete-device structs, DMI quirks table, and many parser/register/unregister helpers. Integration role is the schema and internal API for translating ACPI-described GPIO/clock/regulator resources into Linux consumer abstractions for camera sensors. Risks/study: this is dense and implementation-coupled; flexible naming buffers and multiple capped arrays make bounds and allocation logic important.

## `sources/bpf-next/include/linux/platform_data/x86/intel-mid_wdt.h`
Purpose: Intel MID watchdog platform data. Key symbols: `struct intel_mid_wdt_pdata { irq, probe }`. Depends on `platform_device.h`; integration role is supplying an IRQ and platform-specific extra probe step. Risks/study: callback naming suggests layered probing; no remove hook is exposed.

## `sources/bpf-next/include/linux/platform_data/x86/intel_pmc_ipc.h`
Purpose: inline ACPI-backed IPC mailbox accessor for Intel PMC. Key symbols: command/subcommand constants, `pmc_ipc_cmd`, `pmc_ipc_rbuf`, and inline `intel_pmc_ipc()`. Depends on ACPI and cleanup helpers; integration role is providing a convenient, protocol-specific wrapper around ACPI `\IPCS`. Risks/study: this header contains executable logic and protocol validation, including fixed argument/package sizes and `CONFIG_ACPI` fallback to `-ENODEV`.

## `sources/bpf-next/include/linux/platform_data/x86/intel_scu_ipc.h`
Purpose: public registration and command API for Intel SCU IPC devices. Key symbols: `intel_scu_ipc_data`, register/devm registration helpers, dev-get/put helpers, read/write/update functions, and command submission APIs. Integration role is the primary contract for drivers using the SCU IPC mailbox device. Risks/study: ownership is explicit via returned `intel_scu_ipc_dev *`; command helpers separate “with size” vs simple inferred-size usage.

## `sources/bpf-next/include/linux/platform_data/x86/nvidia-wmi-ec-backlight.h`
Purpose: WMI method/argument definitions for NVIDIA EC backlight control. Key symbols: GUID, method/mode/source enums, and `struct wmi_brightness_args` fixed to a 24-byte ACPI parameter layout. Integration role is a protocol definition for drivers issuing WMI brightness calls. Risks/study: struct size/layout is ABI-critical; `ret` vs `val` usage depends on mode.

## `sources/bpf-next/include/linux/platform_data/x86/p2sb.h`
Purpose: access helper API for Intel P2SB bridge BAR discovery. Key symbol: `p2sb_bar()` with built-in-config gating and `-ENODEV` stub otherwise. Integration role is abstracting optional platform support for sideband MMIO window lookup. Risks/study: callers must handle `-ENODEV` cleanly when feature is not built in.

## `sources/bpf-next/include/linux/platform_data/x86/pmc_atom.h`
Purpose: large Intel Atom PMC register-definition header. Key symbols: PCI IDs, MMIO register offsets/masks, wake-event bits, sleep timers, power-island status bits, D3 status bits, ACPI PM1 bits, and `pmc_atom_read()`. Integration role is low-level register map and bit definitions for Atom PMC drivers/debug code. Risks/study: many BYT/CHT-specific semantic differences are encoded in comments and bit names.

## `sources/bpf-next/include/linux/platform_data/x86/pwm-lpss.h`
Purpose: Intel LPSS PWM board-info/probe API. Key symbols: `struct pwm_lpss_boardinfo` with clock rate, channel count, base-unit width, `bypass`, and AML-interference quirk flag, plus `devm_pwm_lpss_probe()`. Integration role is parameterizing the generic LPSS PWM driver for SoC-specific programming flow. Risks/study: the long comment documents a hardware race around `sw_update`; that behavior is the main study note here.

## `sources/bpf-next/include/linux/platform_data/x86/simatic-ipc-base.h`
Purpose: base platform identifiers for Siemens SIMATIC IPC drivers. Key symbols: `SIMATIC_IPC_DEVICE_*` constants and `struct simatic_ipc_platform { u8 devmode; }`. Integration role is a shared tiny type/ID header across SIMATIC drivers. Risks/study: `devmode` meaning is not described here, so consumers need implementation context.

## `sources/bpf-next/include/linux/platform_data/x86/simatic-ipc.h`
Purpose: DMI parsing helpers and station-ID constants for Siemens SIMATIC IPC. Key symbols: DMI type/group/entry constants, `enum simatic_ipc_station_ids`, `simatic_ipc_get_station_id()`, and `simatic_ipc_find_dmi_entry_helper()`. Depends on DMI APIs and the base header; integration role is extracting platform identity from OEM DMI entries. Risks/study: header contains real parsing code over raw DMI bytes, so length checks and packed layout are relevant.

## `sources/bpf-next/include/linux/platform_data/x86/soc.h`
Purpose: Intel x86 SoC-detection helpers. Key symbols: macro-generated `soc_intel_is_{byt,cht,apl,glk,cml}()` using `x86_match_cpu()`, with non-x86 fallbacks returning `false`. Integration role is lightweight model detection for platform drivers. Risks/study: availability is compile-time gated by `CONFIG_X86`.

## `sources/bpf-next/include/linux/platform_data/x86/spi-intel.h`
Purpose: board-info for Intel PCH/PCU SPI flash controller driver. Key symbols: `enum intel_spi_type` and `struct intel_spi_boardinfo { type, set_writeable, data }`. Integration role is selecting controller variant and optional chipset-specific write-enable flow. Risks/study: `set_writeable` directly manipulates flash write-protection behavior.

## `sources/bpf-next/include/linux/platform_data/xilinx-ll-temac.h`
Purpose: Xilinx LL TEMAC platform data. Key symbols: checksum-enable booleans, MAC address, MDIO clock/bus/PHY info, endian flags, shared indirect-register lock, and RX/TX IRQ coalescing settings in `struct ll_temac_platform_data`. Integration role is describing both MAC/MDIO topology and DMA/IRQ tuning. Risks/study: comment notes the same lock must be shared across dual interfaces of one TEMAC block.

## `sources/bpf-next/include/linux/platform_data/xtalk-bridge.h`
Purpose: SGI Xtalk bridge platform resources/topology. Key symbols: `struct xtalk_bridge_platform_data` with memory/IO resources, bridge/intr addresses, offsets, `nasid`, and `masterwid`. Integration role is exposing bridge windows and NUMA/topology identity to the driver. Risks/study: architecture-specific resource offsets are central.

## `sources/bpf-next/include/linux/platform_device.h`
Purpose: core Linux platform-device/platform-driver API. Key symbols: `struct platform_device`, `platform_device_info`, `struct platform_driver`, many registration/resource/IRQ helpers, convenience macros like `module_platform_driver()`, and PM sleep op wiring. Depends on the generic device model; integration role is the foundational bus abstraction used by nearly every platform-data header above. Risks/study: many helpers deep-copy data/properties, while others require explicit lifetime management; note the strong separation between simple legacy registration and fuller `platform_device_register_full()`.

## `sources/bpf-next/include/linux/platform_profile.h`
Purpose: generic sysfs-facing platform performance-profile API. Key symbols: `enum platform_profile_option`, `struct platform_profile_ops`, registration/removal helpers, and notification/cycle functions. Integration role is exposing platform thermal/performance mode choices in a common class device. Risks/study: `probe` and `hidden_choices` shape which profiles are visible/settable; driver callbacks must keep firmware state and sysfs in sync.

## `sources/bpf-next/include/linux/pldmfw.h`
Purpose: generic PLDM firmware-update engine interface. Key symbols: record/descriptor/component structs, many PLDM descriptor/classification/activation constants, `enum pldmfw_update_mode`, `struct pldmfw`, `struct pldmfw_ops`, and `pldmfw_flash_image()`. Integration role is a reusable parser/executor framework for PLDM package records and components, with driver-supplied matching/transfer/flash/finalize operations. Risks/study: linked-list-based record/component/descriptor topology and version-string encodings are protocol-facing; this is not mere platform data.

## `sources/bpf-next/include/linux/plist.h`
Purpose: API for descending-priority sorted lists. Key symbols: `PLIST_HEAD_INIT`, `PLIST_NODE_INIT`, init helpers, `plist_add/del/requeue`, iteration macros, emptiness checks, and `plist_first/last(_entry)` helpers. Depends on `list.h` and `plist_types.h`; integration role is providing a generic priority-ordered container used by kernel subsystems such as locking/scheduling-related code. Risks/study: the data structure is a list-of-lists with O(K) insertion; comments are the main specification and worth preserving.

## `sources/bpf-next/include/linux/plist_types.h`
Purpose: raw type definitions backing `plist.h`. Key symbols: `struct plist_head { struct list_head node_list; }` and `struct plist_node { int prio; struct list_head prio_list, node_list; }`. Integration role is splitting types from API helpers for include hygiene. Risks/study: minimal but ABI-relevant to any code embedding `plist_node`.

## `sources/bpf-next/include/linux/pm-trace.h`
Purpose: PM trace support interface. Key symbols: `pm_trace_enabled`, `pm_trace_rtc_abused`, helpers `pm_trace_rtc_valid()`, `pm_trace_is_enabled()`, trace-generation prototypes, and `TRACE_DEVICE` macro with config-dependent stubs. Integration role is optional suspend/resume tracing using RTC-backed fingerprints. Risks/study: under `!CONFIG_PM_TRACE`, macros collapse to no-ops, so callers must not rely on side effects.

## `sources/bpf-next/include/linux/pm.h`
Purpose: central Linux power-management API and data model. Key symbols: `pm_message_t`, the very large `struct dev_pm_ops`, PM-op helper macros, PM event constants/messages, runtime PM enums, `dev_pm_info`, `dev_pm_domain`, many generic PM helpers, and compile-time stubs. Integration role is the core contract between device drivers, buses, PM domains, and the PM core for system sleep, hibernation, and runtime PM. Risks/study: this header is specification-heavy; understanding callback ordering/semantics and the config-gated helper macros is essential before touching any PM-enabled driver.

## `sources/bpf-next/include/linux/pm_clock.h`
Purpose: PM-clock helper API for managing device clocks during PM transitions. Key symbols: `struct pm_clk_notifier_block`, runtime-PM helper macros, `pm_clk_*` management functions, and config-gated stubs. Integration role is letting subsystems/drivers register/manage clocks tied to device power state and optionally add bus notifiers. Risks/study: behavior changes substantially with `CONFIG_PM_CLK`/`CONFIG_HAVE_CLK`; the “no clocks” predicate inspects `dev->power.subsys_data`.
