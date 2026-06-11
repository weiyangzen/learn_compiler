## `sources/bpf-next/include/linux/platform_data/cros_ec_commands.h`
- Auto-generated ChromeOS EC host-command ABI header. It defines transport/protocol constants, memory-map offsets, response/status enums, and the packed request/response layouts for a very large command surface.
- Important symbols: `EC_PROTO_VERSION`, `EC_VER_MASK()`, LPC/ACPI I/O addresses, `EC_MEMMAP_*` offsets, `enum ec_status`, `enum host_event_code`, protocol v2/v3/v4 packet structs (`ec_host_request`, `ec_host_response`, `ec_host_request4`, `ec_host_response4`), and many `EC_CMD_*` command IDs grouped by subsystem.
- Dependencies are minimal but ABI-critical: `<linux/bits.h>` for `BIT()/GENMASK()` and `<linux/types.h>` for fixed-width types. Alignment wrappers like `__ec_align4` and flexible-array usage are central to layout compatibility.
- Integration role: shared contract between kernel EC transport/core code and subsystem drivers (sensors, charge, USB-PD, fingerprint, UCSI, etc.). `cros_ec_proto.h` builds directly on these command/response definitions.
- Risks/study notes: this file is extremely sensitive to struct packing, field order, endianness assumptions, versioned command semantics, and variable-length payload handling. Several comments document deprecated names and command-version migrations; consumers must key off command version/feature bits instead of assuming one stable layout.

## `sources/bpf-next/include/linux/platform_data/cros_ec_proto.h`
- Core protocol-facing platform header for ChromeOS EC devices. It wraps the raw command ABI with kernel-side transport/device abstractions.
- Important symbols: device names (`CROS_EC_DEV_*`), overhead constants (`EC_MAX_REQUEST_OVERHEAD`, `EC_MAX_RESPONSE_OVERHEAD`), `struct cros_ec_command`, `struct cros_ec_device`, `struct cros_ec_platform`, `struct cros_ec_dev`, and helper prototypes like `cros_ec_cmd_xfer()`, `cros_ec_get_next_event()`, and `cros_ec_check_features()`.
- Dependencies: generic device/locking/notifier headers plus `cros_ec_commands.h`. `struct cros_ec_device` embeds transport callbacks, buffers, notifier heads, and cached protocol/event capability state.
- Integration role: this is the glue layer transport drivers and functional EC clients share. It abstracts command submission, packet transport, feature discovery, host sleep/event handling, and child platform-device registration.
- Risks/study notes: `cros_ec_device` is concurrency-heavy and stateful; buffer alignment, `lock`, suspend/wake fields, and event versioning all matter. `event_data` is fixed to the v3 MKBP layout, so readers should watch for assumptions about maximum event payload format.

## `sources/bpf-next/include/linux/platform_data/cros_ec_sensorhub.h`
- Sensor-hub support header for ChromeOS EC MEMS/IIO integration. It models sensor IDs, FIFO/ring samples, timestamp filtering, and callback registration.
- Important symbols: `struct cros_ec_sensor_platform`, push callback typedef `cros_ec_sensorhub_push_data_cb_t`, `struct cros_ec_sensors_ring_sample`, overflow/filter/batch-state structs, and the top-level `struct cros_ec_sensorhub`.
- Dependencies: `ktime`, `mutex`, `notifier`, and `cros_ec_commands.h`; it also forward-declares `struct iio_dev`. The hub stores parsed `ec_params_motion_sense` / `ec_response_motion_sense` buffers from the EC ABI.
- Integration role: sits between EC motion-sense FIFO events and per-sensor IIO devices, handling timestamp correction/interpolation and fanout via registered push callbacks.
- Risks/study notes: timestamp quality is a major concern here, reflected by overflow tracking, median-filter history, and “future timestamp” shaving counters. The packed ring sample layout and per-sensor batching logic are likely correctness hotspots.

## `sources/bpf-next/include/linux/platform_data/cros_usbpd_notify.h`
- Tiny notifier API for ChromeOS USB-PD events.
- Important symbols: `cros_usbpd_register_notify()` and `cros_usbpd_unregister_notify()`.
- Dependency is only `<linux/notifier.h>`.
- Integration role: provides a global registration surface for listeners that want USB-PD notifications sourced from ChromeOS EC/PD code.
- Risks/study notes: no event payload or notifier semantics are described here, so callers must rely on the implementation and notifier contract elsewhere.

## `sources/bpf-next/include/linux/platform_data/crypto-ux500.h`
- Platform-data definitions for UX500 crypto/hash drivers.
- Important symbols: `struct hash_platform_data` with DMA engine hookup via `mem_to_engine` and `dma_filter`, and `struct cryp_platform_data` with STE DMA40 channel configs for both directions.
- Dependencies: DMAEngine core plus `dma-ste-dma40.h`.
- Integration role: board/platform code supplies DMA routing details to crypto drivers that cannot discover them generically.
- Risks/study notes: the `void *mem_to_engine` field is loosely typed, so consumers must agree on its exact meaning. DMA filter correctness is platform-specific and can silently break channel allocation.

## `sources/bpf-next/include/linux/platform_data/davinci-cpufreq.h`
- Platform contract for TI DaVinci cpufreq support.
- Important symbols: `struct davinci_cpufreq_config` with `freq_table`, `set_voltage()`, and `init()`, plus `davinci_cpufreq_init()` with a `CONFIG_CPU_FREQ` stub.
- Dependency is `linux/cpufreq.h`.
- Integration role: lets SoC/board code provide voltage-scaling and frequency-table hooks used by the cpufreq driver.
- Risks/study notes: voltage changes are indexed by frequency-table entry, so table ordering and regulator coupling must match. The compile-time stub hides missing support cleanly but can also mask integration gaps.

## `sources/bpf-next/include/linux/platform_data/davinci_asp.h`
- Platform data for TI DaVinci McASP audio serial port instances.
- Important symbols: `struct davinci_mcasp_pdata` with DMA offsets/queues, SRAM pool sizing, clocking flags (`enable_channel_combine`, `i2s_accurate_sck`), serializer configuration, TDM slot counts, DMA channels, and mode/version fields. Aliased legacy name: `snd_platform_data`.
- Dependency: `linux/genalloc.h`.
- Integration role: parameterizes the McASP driver with board wiring, DMA plumbing, SRAM usage, and protocol mode details.
- Risks/study notes: the comments highlight behavior changes around channel combining and accurate serial clock generation. Serializer direction arrays and version/mode combinations are likely easy to misconfigure.

## `sources/bpf-next/include/linux/platform_data/dma-dw.h`
- Platform-data header for Synopsys DesignWare DMA controllers and slave endpoints.
- Important symbols: hardware limits (`DW_DMA_MAX_NR_*`, burst bounds), `struct dw_dma_slave` for per-client routing/handshake polarity, and `struct dw_dma_platform_data` for controller-wide topology, channel order/priority, widths, burst sizes, `protctl`, and quirks.
- Dependencies: `bits.h`, `types.h`, forward-declared `struct device`.
- Integration role: older platform-instantiated DW-DMA users pass this data to describe non-discoverable hardware capabilities and per-slave DMA request lines.
- Risks/study notes: many fields are “raw hardware capability” numbers, so bad values can break transfer programming without type safety. `data_width[]`, `multi_block[]`, and `max_burst[]` are fixed-size arrays keyed by master/channel count and must match `nr_*`.

## `sources/bpf-next/include/linux/platform_data/dma-hsu.h`
- Minimal platform-data definition for High Speed UART DMA.
- Important symbols: `struct hsu_dma_slave` with `dma_dev` and `chan_id`.
- Dependency is only a forward-declared `struct device`.
- Integration role: associates an HSU client with a specific DMA controller instance and channel ID.
- Risks/study notes: the interface is intentionally small and rigid; static channel numbering means platform mismatches will fail at runtime rather than compile time.

## `sources/bpf-next/include/linux/platform_data/dma-iop32x.h`
- Internal/platform-facing definitions for Intel IOP32x/IOP33x ADMA.
- Important symbols: slot sizing/debug macros, device IDs (`DMA0_ID`, `DMA1_ID`, `AAU_ID`), and core structs `iop_adma_device`, `iop_adma_chan`, `iop_adma_desc_slot`, plus `iop_adma_platform_data`.
- Dependencies: DMAEngine, interrupts, basic types. The channel/descriptor structs embed list heads, tasklets, and async-tx descriptors.
- Integration role: this is closer to driver-internal ABI than simple board data; it describes descriptor pool organization and capability masks used by the ADMA engine.
- Risks/study notes: descriptor grouping and slot math are central here (`IOP_ADMA_SLOT_SIZE`, `iop_hw_desc_slot_idx`). The `iop_paranoia()` macro can turn debug-only conditions into `BUG_ON()`.

## `sources/bpf-next/include/linux/platform_data/dma-mcf-edma.h`
- Platform-data header for ColdFire eDMA.
- Important symbols: exported filter helper `mcf_edma_filter_fn()`, `MCF_EDMA_FILTER_PARAM(ch)`, and `struct mcf_edma_platform_data` with channel count plus DMA slave map table.
- Dependency is a forward-declared `struct dma_slave_map`.
- Integration role: provides static channel/slave mapping used by the eDMA engine and its clients.
- Risks/study notes: `MCF_EDMA_FILTER_PARAM(ch)` casts an integer channel to `void *`, so consumer/producer agreement on pointer-sized integer transport is assumed.

## `sources/bpf-next/include/linux/platform_data/dma-mv_xor.h`
- Marvell XOR DMA platform-data definition.
- Important symbols: device name `MV_XOR_NAME`, `struct mv_xor_channel_data` with `dma_cap_mask_t`, and `struct mv_xor_platform_data` with a channel array.
- Dependencies: DMAEngine and `linux/mbus.h`.
- Integration role: board/platform code describes per-channel capability masks for the XOR engine.
- Risks/study notes: this interface is very sparse; channel count is implicit in external registration, so consumers must know how many entries the `channels` pointer references.

## `sources/bpf-next/include/linux/platform_data/dmtimer-omap.h`
- Platform-data API for OMAP DMTIMER blocks.
- Important symbols: `struct omap_dm_timer_ops` with the full operational vtable for request/free/enable/configure/read/write operations, and `struct dmtimer_platform_data` with SoC quirks/capabilities and context-loss callback.
- Dependencies: forward references to timer, device-node, clock, and platform-device types.
- Integration role: decouples generic users of OMAP timers from the low-level implementation by passing an ops table and capability bits through platform data.
- Risks/study notes: large function-pointer surface means partial or inconsistent implementations can produce subtle runtime failures. `set_timer_src` is explicitly OMAP1-only, so callers need SoC-aware behavior.

## `sources/bpf-next/include/linux/platform_data/ds620.h`
- Platform-data for the DS620 temperature sensor / thermostat.
- Important symbol: `struct ds620_platform_data` with `pomode`, which configures the thermostat output pin mode.
- Dependencies: basic types and I2C definitions.
- Integration role: board code can override the device’s thermostat output behavior at probe time.
- Risks/study notes: only one setting is exposed here; all behavior is encoded as numeric mode values documented in comments and external docs, so mis-set values are easy.

## `sources/bpf-next/include/linux/platform_data/dsa.h`
- Legacy platform-data description for Distributed Switch Architecture switch chips.
- Important symbols: `DSA_MAX_PORTS` and `struct dsa_chip_data` with per-port `netdev` references, `eeprom_len`, and `port_names`.
- Dependency is only forward-declared `struct device`.
- Integration role: tells a DSA switch driver how ports are wired and which ports are CPU links, DSA links, user ports, or unused.
- Risks/study notes: semantics are string-based (`"cpu"`, `"dsa"`, `NULL`, others), which is flexible but brittle compared with structured descriptions. Port count is fixed at 12 here.

## `sources/bpf-next/include/linux/platform_data/edma.h`
- TI EDMA platform header describing controller/channel/slot concepts and board-specific mapping data.
- Important symbols: `enum dma_event_q`, channel/slot packing macros (`EDMA_CTLR_CHAN`, `EDMA_FILTER_PARAM`), `struct edma_rsv_info`, and `struct edma_soc_info` with queue defaults, reserved resources, memcpy channels, xbar mapping, and slave map.
- Dependency is a forward-declared `struct dma_slave_map`.
- Integration role: used by EDMA controller/clients to represent SoC event routing and static reservation policy that generic DMAEngine APIs do not encode.
- Risks/study notes: channel IDs encode controller and channel in one integer, so callers must use the helper macros consistently. Reservation arrays are raw `[start,end]` pairs with no extra typing.

## `sources/bpf-next/include/linux/platform_data/elm.h`
- Platform interface for TI’s BCH Error Location Module used with NAND BCH ECC.
- Important symbols: `enum bch_ecc`, `ERROR_VECTOR_MAX`, `struct elm_errorvec`, and the conditional APIs `elm_decode_bch_error_page()` / `elm_config()`.
- Dependencies: implicit kernel types and `IS_ENABLED(CONFIG_MTD_NAND_OMAP_BCH)` for stub selection.
- Integration role: NAND code can configure the ELM and decode ECC syndromes when the hardware-backed BCH path is enabled.
- Risks/study notes: the public API silently degrades to inline no-op / `-ENOSYS` stubs when the config is off, so callers must handle both compile-time and runtime absence. `error_loc[16]` couples maximum correction strength to the supported BCH modes.

## `sources/bpf-next/include/linux/platform_data/emc2305.h`
- Platform-data for the EMC2305 fan controller / cooling device.
- Important symbols: `EMC2305_PWM_MAX` and `struct emc2305_platform_data` containing thermal cooling-state limits, channel count, output/polarity masks, per-channel PWM minimums and frequencies, and a `pwm_separate` mode flag.
- Integration role: configures how many PWM outputs are active and how the cooling driver should interpret them.
- Risks/study notes: array fields are fixed to 5 channels while `pwm_num` is runtime-configured, so bounds discipline is required. Bitmask fields must stay aligned with actual populated channels.

## `sources/bpf-next/include/linux/platform_data/emif_plat.h`
- TI EMIF platform-data header for DDR/LPDDR configuration.
- Important symbols: low-power mode and capability macros, `struct ddr_device_info`, `struct emif_custom_configs`, and `struct emif_platform_data` with device info, timing tables, min-tCK data, custom policies, and EMIF/PHY revision IDs.
- Dependencies: external LPDDR timing structs are referenced but not defined here.
- Integration role: board/SoC code passes memory-device characteristics and policy knobs to the EMIF driver so it can program timings and low-power behavior.
- Risks/study notes: timing/configuration correctness depends on out-of-file structures and datasheet-derived values; this header only defines the transport. The mask-driven `custom_configs` model means unset fields must be ignored by consumers.

## `sources/bpf-next/include/linux/platform_data/g762.h`
- Platform-data for the G762 fan controller.
- Important symbol: `struct g762_platform_data` with startup voltage, gear mode, PWM polarity, and clock frequency.
- Integration role: allows board code to override chip defaults during driver initialization.
- Risks/study notes: comments explicitly warn that sparse initialization can overwrite bootloader-provided settings with defaults, so partial platform data must be used carefully.

## `sources/bpf-next/include/linux/platform_data/gpio-htc-egpio.h`
- Platform description for HTC’s simple EGPIO GPIO/IRQ expander.
- Important symbols: `HTC_EGPIO_OUTPUT`, `HTC_EGPIO_INPUT`, `struct htc_egpio_chip` describing a GPIO register range, and `struct htc_egpio_platform_data` describing bus/register widths, IRQ block layout, ACK behavior, and chip descriptors.
- Integration role: board code declares register windows and IRQ/GPIO allocation so the expander driver can instantiate gpiochips and irqchips.
- Risks/study notes: direction and initial values are bitfields sized by `num_gpios`, so register width and chip span must line up exactly. `invert_acks` indicates hardware-level ACK polarity quirks that are easy to get wrong.

## `sources/bpf-next/include/linux/platform_data/gpio-omap.h`
- Register and platform-data definitions for OMAP GPIO/MPUIO banks across multiple SoC generations.
- Important symbols: extensive register offset macros for OMAP1/7xx/16xx/24xx/4, `OMAP_MAX_GPIO_LINES`, `struct omap_gpio_reg_offs`, and `struct omap_gpio_platform_data`.
- Dependencies: IO/platform-device headers outside assembly.
- Integration role: lets a generic OMAP GPIO driver select the right register map and bank behavior per SoC/bank, including wakeup, debounce, context-loss, and MPUIO special cases.
- Risks/study notes: this header carries a lot of SoC-generation variation; using the wrong `regs` table or bank flags will corrupt register access patterns. `irqenable_inv` shows some banks invert enable semantics, another easy integration trap.

## `sources/bpf-next/include/linux/platform_data/gpio/gpio-amd-fch.h`
- Platform-data for AMD FCH GPIO exposure.
- Important symbols: driver name `AMD_FCH_GPIO_DRIVER_NAME`, a set of register index macros for selected GPIOs, and `struct amd_fch_gpio_pdata` with register/name arrays.
- Integration role: lets platform code publish a subset of FCH GPIO registers with stable naming.
- Risks/study notes: the platform data uses parallel arrays (`gpio_reg`, `gpio_names`) indexed by `gpio_num`; mismatched lengths/order will mislabel pins. The header encodes only register indices, not richer pin capabilities.

## `sources/bpf-next/include/linux/platform_data/gpio_backlight.h`
- Minimal platform-data wrapper for a GPIO-controlled backlight device.
- Important symbol: `struct gpio_backlight_platform_data` containing a back-reference `struct device *dev`.
- Integration role: simple handoff from board/platform code to the backlight driver.
- Risks/study notes: the API surface is tiny and legacy-style; ownership/lifetime of the referenced `dev` is the main concern.

## `sources/bpf-next/include/linux/platform_data/gpmc-omap.h`
- OMAP GPMC platform-data and timing model header.
- Important symbols: `GPMC_CS_NUM`, timing structs (`gpmc_bool_timings`, `gpmc_timings`, `gpmc_device_timings`), configuration macros (burst/device-width/mux/wait-pin), `struct gpmc_settings`, per-chip-select `struct gpmc_omap_cs_data`, and top-level `struct gpmc_omap_platform_data`.
- Integration role: captures both device-facing timing requirements and controller-programming choices so the GPMC driver can compute/configure chip-select windows correctly.
- Risks/study notes: comments stress that units differ between fields and registers (ns vs ps vs cycles), which is a classic source of misprogramming. Each CS entry may point at either device timings or already-computed controller timings, so callers need a clear ownership model.

## `sources/bpf-next/include/linux/platform_data/gsc_hwmon.h`
- Platform-data for GSC hwmon/ADC channels.
- Important symbols: `enum gsc_hwmon_mode`, `struct gsc_hwmon_channel`, and `struct gsc_hwmon_platform_data` with a counted flexible array `channels[] __counted_by(nchannels)`.
- Integration role: board code describes each measured register/channel, voltage scaling parameters, and global ADC/fan settings for the hwmon driver.
- Risks/study notes: the counted flexible-array annotation is ABI-relevant and helps bounds checking, but it assumes `nchannels` is correct. Voltage interpretation depends on `mvoffset` and divider values being board-accurate.

## `sources/bpf-next/include/linux/platform_data/hirschmann-hellcreek.h`
- Platform-data for the Hirschmann Hellcreek TSN switch.
- Important symbol: `struct hellcreek_platform_data` with switch name, port count, 100/1000 Mbps mode flag, TSN feature flags (`qbv_*`, `qbu_support`), and `module_id`.
- Integration role: conveys hardware SKU/feature configuration to the switch driver.
- Risks/study notes: several fields are plain `int` booleans rather than `bool`, so there is no type-level validation. TSN capability exposure is entirely platform-declared here.

## `sources/bpf-next/include/linux/platform_data/hsmmc-omap.h`
- OMAP HSMMC platform-data definition.
- Important symbols: controller quirk flags (`OMAP_HSMMC_*`), `struct omap_hsmmc_dev_attr`, and `struct omap_hsmmc_platform_data` with bus caps, PM caps, voltage/feature flags, register offset, OCR mask, and naming/version fields.
- Integration role: board/SoC code supplies controller capabilities and board wiring constraints to the MMC host driver.
- Risks/study notes: several booleans affect power sequencing and regulator handling (`nonremovable`, `no_regulator_off_init`), so incorrect values can cause boot/storage failures. Feature bits mix SoC integration facts and driver behavior toggles.

## `sources/bpf-next/include/linux/platform_data/huawei-gaokun-ec.h`
- Public API for the Huawei Matebook E Go embedded controller support.
- Important symbols: UCSI read/write sizes, smart-charge buffer sizing, device names, opaque forward declarations, notifier registration helpers, generic EC read/write helpers, PSY helpers, and UCSI helpers such as `gaokun_ec_ucsi_get_reg()` and `gaokun_ec_ucsi_pan_ack()`.
- Dependencies are intentionally light; this is an interface header, not a layout/ABI description of on-wire packets beyond size constants.
- Integration role: shared contract for Huawei EC core, power-supply integration, and UCSI-facing code.
- Risks/study notes: fixed request/response sizes imply a rigid firmware protocol. The header exposes opaque `u8` buffers rather than typed packet structs, so field interpretation lives elsewhere and must stay synchronized.

## `sources/bpf-next/include/linux/platform_data/i2c-gpio.h`
- Platform-data for the bit-banged `i2c-gpio` adapter.
- Important symbols: `struct i2c_gpio_platform_data` with timing (`udelay`, `timeout`) and electrical/drive-mode flags for SDA/SCL.
- Integration role: board code describes whether pins are open-drain, output-only, or missing pull-ups so the software I2C implementation can drive/read lines correctly.
- Risks/study notes: the comments make it clear some flags intentionally model non-compliant buses. Electrical semantics directly affect correctness, especially when output-only pins are paired with clock stretching.

## `sources/bpf-next/include/linux/platform_data/i2c-imx.h`
- Simple platform-data header for i.MX I2C controllers.
- Important symbol: `struct imxi2c_platform_data` with `bitrate`.
- Integration role: supplies desired bus speed to the MXC I2C driver.
- Risks/study notes: only bitrate is configurable here, so any other hardware quirks must be handled elsewhere.

## `sources/bpf-next/include/linux/platform_data/i2c-mux-gpio.h`
- Platform-data for GPIO-driven I2C muxes.
- Important symbols: `I2C_MUX_GPIO_NO_IDLE` and `struct i2c_mux_gpio_platform_data` with parent adapter number, bus numbering base, GPIO bit patterns per channel, idle pattern, and settle delay.
- Integration role: lets the mux driver switch downstream buses by writing GPIO combinations.
- Risks/study notes: `values[]` and `n_values` define the mux truth table; ordering mistakes remap buses. The idle behavior is optional and encoded with a sentinel constant.

## `sources/bpf-next/include/linux/platform_data/i2c-mux-reg.h`
- Platform-data for register-driven I2C muxes.
- Important symbols: `struct i2c_mux_reg_platform_data` with parent/base numbering, channel values, endianness, write-only behavior, idle value, MMIO register pointer, and register size.
- Integration role: same logical role as `i2c-mux-gpio`, but the selector lives in a memory/register window rather than GPIOs.
- Risks/study notes: raw `void __iomem *reg` plus `reg_size` means the driver depends on correctly mapped register access width and endian selection. `write_only` changes how state can be restored/read back.

## `sources/bpf-next/include/linux/platform_data/i2c-ocores.h`
- Platform-data for the OpenCores I2C controller driver.
- Important symbols: `struct ocores_i2c_platform_data` with register stride/width, input and bus clocks, endianness, and a static `i2c_board_info` device list.
- Integration role: board/platform code supplies controller register geometry and optionally child devices connected to the bus.
- Risks/study notes: clock values are in kHz and register geometry is driver-critical; wrong values will break timing or MMIO access. The attached device list is static legacy enumeration, so lifetime and accuracy of `devices` matter.
