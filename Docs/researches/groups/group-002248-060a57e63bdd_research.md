## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/lmedm04.c`
- Purpose: full DVB-USB-v2 driver for Leaguer LME2510/LME2510C-based DVB-S boxes, including firmware download, USB control transport, custom I2C bridge, PID filtering, signal/stat handling, RC decoding, frontend/tuner autodetect, and device registration.
- Important symbols: `struct lme2510_state` is the central runtime state; `lme2510_usb_talk()` is the raw USB command path; `lme2510_i2c_xfer()` implements the bridge protocol; `lme_firmware_switch()` chooses firmware by USB PID and detected frontend; `dm04_lme2510_frontend_attach()` and `dm04_lme2510_tuner()` probe/attach supported demod+tuner combos.
- Configuration and dependencies: module params `debug`, `firmware`, `pid`; firmware names are hardcoded per hardware family; depends on DVB USB core plus frontend/tuner drivers such as `tda10086`, `stv0288`, `stv0299`, `m88rs2000`, `tda826x`, `ix2505v`, `dvb-pll`, `ts2020`, and RC core.
- Integration role: bridges vendor USB protocol into standard DVB frontend ops, then wraps underlying frontend methods (`read_status`, `read_signal_strength`, `set_voltage`, etc.) so lock and signal data can come from interrupt packets while streaming.
- Risks: function-local `static` transfer buffers in `lme2510_enable_pid()` and `lme2510_i2c_xfer()` are shared across devices, but locking is per-device; frontend detection order changes firmware choice and behavior; many protocol bytes are magic values from reverse-engineered hardware behavior; interrupt URB is always resubmitted, so persistent endpoint issues can churn.
- Study notes: the probe path is “USB bridge first, demod/tuner identity second”; signal strength/CNR are synthesized differently per tuner family; RS2000 is treated specially for voltage forwarding and interrupt timeout lock loss.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/lmedm04.h`
- Purpose: local protocol/header companion for `lmedm04.c`.
- Important symbols: command byte macros for stream/PID/LNB control (`LME_ST_ON_W`, `LME_ZERO_PID`, `LME_ALL_PIDS`, `LME_VOLTAGE_L/H`, `LNB_ON/OFF`) and the `s7395_inittab[]` register init script for STV0288-based hardware.
- Integration role: supplies opaque command payloads consumed directly by USB control helpers and the demod config structure in `lmedm04.c`.
- Risks: almost all content is hardware magic with no validation layer; changing byte order or terminators would break device protocol silently.
- Study notes: this file captures the driver’s vendor protocol contract more than C abstractions.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-demod.c`
- Purpose: standalone DVB-T demodulator module for MaxLinear MxL111SF, exposing a `dvb_frontend`.
- Important symbols: `struct mxl111sf_demod_state`; callback indirection via `mxl111sf_demod_config`; TPS readers (`mxl1x1sf_demod_get_tps_*`); lock readers; `mxl111sf_demod_set_frontend()` which calls the tuner, applies a PHY PLL patch, then resets IRQ status.
- Dependencies: register definitions from `mxl111sf-reg.h`; transport callbacks are provided by the parent USB driver through `read_reg`, `write_reg`, and `program_regs`.
- Integration role: used by `mxl111sf.c` when the device is run in SoC/DVB-T mode; reports frontend caps and feeds DVB core status/SNR/BER/UCBLOCKS.
- Risks: BER/SNR math is effectively disabled unless `MXL111SF_DEMOD_ENABLE_CALCULATIONS` is defined, so BER/SNR can legitimately read as zero; unexpected register values fall through without initializing output enums; `get_frontend()` ignores helper return codes.
- Study notes: lock status is composed from several separate demod bits, not a single hardware “locked” flag.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-demod.h`
- Purpose: public attach/config header for the MxL111SF demod module.
- Important symbols: `struct mxl111sf_demod_config` defines the parent-provided register access/programming callbacks; `mxl111sf_demod_attach()` is conditionally declared.
- Integration role: allows the USB bridge driver to instantiate the demod without directly owning its state layout.
- Risks: if `CONFIG_DVB_USB_MXL111SF` is off, the inline stub only logs and returns `NULL`, so attach failures are compile-time-configuration dependent.
- Study notes: the demod module is intentionally thin and delegates all bus access upward.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-gpio.c`
- Purpose: GPIO and pin-mux control for MxL111SF, including both native GPIO registers and external PCA9534 port-expander handling.
- Important symbols: `mxl111sf_set_gpo_state()`, `mxl111sf_get_gpi_state()`, `mxl111sf_config_gpio_pins()`, `mxl111sf_config_pin_mux_modes()`, `mxl111sf_gpio_mode_switch()`.
- Dependencies: uses raw register access helpers plus Linux I2C transfers on the device adapter; mode constants come from `mxl111sf-gpio.h`.
- Integration role: used during frontend bring-up in `mxl111sf.c` to switch between DVB-T, ATSC, and Mobile-H wiring modes and to configure TS/SPI/I2S pin roles.
- Risks: PCA9534 helpers ignore `state->port_expander_addr` and always talk to fixed `0x40>>1`; several `i2c_transfer()` calls ignore return values; mode-switch sequencing is timing-sensitive and implemented with hardcoded sleeps.
- Study notes: this file is where board-level routing lives; the chip can repurpose many pins between MPEG TS, SPI, BT656/I2S, and GPIO.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-gpio.h`
- Purpose: GPIO/pin-mux declarations for the MxL111SF support code.
- Important symbols: GPIO mode constants `MXL111SF_GPIO_MOD_*`, `enum mxl111sf_mux_config`, and prototypes for GPIO and pin-mux helpers.
- Integration role: shared interface between board-level setup in `mxl111sf.c` and implementation in `mxl111sf-gpio.c`.
- Risks: the enums are ABI-like within this driver family; callers must match the intended electrical mode.
- Study notes: pin-mux mode names encode transport direction and format, which helps map stream endpoint code back to hardware wiring.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-i2c.c`
- Purpose: I2C master implementation for MxL111SF, with both software bit-banged and hardware-assisted engines.
- Important symbols: SW engine helpers (`mxl111sf_i2c_start/stop/ack/nack`, `mxl111sf_i2c_bitbang_sendbyte/recvbyte`), HW engine helpers (`mxl111sf_i2c_hw_xfer_msg()`, `mxl111sf_i2c_check_status()`, `mxl111sf_i2c_readagain()`), top-level `mxl111sf_i2c_xfer()`.
- Dependencies: raw register/USB control helpers from `mxl111sf.c`; device revision decides engine choice (`chip_rev > MXL111SF_V6` => hardware I2C).
- Integration role: this is the adapter algorithm exposed to demods, tuners, GPIO expanders, and EEPROM reads through `mxl111sf.c`.
- Risks: implementation handles messages one at a time, so there is no explicit repeated-start preservation across `num > 1`; heavy use of magic control bytes and fixed 26-byte USB payload formats; cleanup/exit paths often ignore send errors.
- Study notes: the hardware engine transfers data in 8-byte FIFO blocks and has explicit workarounds for FIFO-empty conditions during reads.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-i2c.h`
- Purpose: declaration header for the MxL111SF I2C adapter implementation.
- Important symbols: `mxl111sf_i2c_xfer()`.
- Integration role: plugged into `struct i2c_algorithm` in `mxl111sf.c`.
- Study notes: intentionally minimal; all protocol detail lives in the `.c` file.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-phy.c`
- Purpose: low-level PHY/device-mode programming for the MxL111SF core.
- Important symbols: `mxl111sf_init_tuner_demod()` register script, `mxl1x1sf_soft_reset()`, `mxl1x1sf_set_device_mode()`, `mxl111sf_config_mpeg_in()`, `mxl111sf_init_i2s_port()`, `mxl111sf_config_spi()`, `mxl111sf_idac_config()`.
- Dependencies: register constants from `mxl111sf-reg.h`; raw register helpers from `mxl111sf.c`.
- Integration role: used by the main driver to switch between SoC vs tuner mode, configure TS/I2S/SPI ingress, enable USB output, and steer RF path via IDAC.
- Risks: page switching via register `0x00` is manual and stateful; most programming is opaque hardware tuning data; callers must provide correct mode/polarity combinations or transport will be miswired.
- Study notes: this file is the hardware setup layer beneath both demod and tuner attachments.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-phy.h`
- Purpose: exported PHY-control API for MxL111SF support modules.
- Important symbols: reset, mode-switch, USB-output, MPEG/I2S/SPI, and IDAC configuration prototypes.
- Integration role: consumed mainly by `mxl111sf.c` and `mxl111sf-tuner.c`.
- Study notes: exposes board/transport setup, not frontend policy.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-reg.h`
- Purpose: central register map and bit definitions for MxL111SF support code.
- Important symbols: demod status/TPS registers, MPEG/I2S transport registers, tuner IF and RF-power registers, IDAC controls, and v8 SPI register.
- Integration role: shared by demod, tuner, PHY, GPIO, and I2C code to avoid duplicated literal addresses.
- Risks: many registers are aliased for different field interpretations at the same address, so correct contextual use matters; v6 and v8 definitions coexist in one header.
- Study notes: this header is the quickest way to map “magic numbers” in the companion `.c` files back to hardware meaning.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-tuner.c`
- Purpose: standalone CMOS tuner module for the MxL111SF analog/RF front-end.
- Important symbols: `struct mxl111sf_tuner_state`; callback indirection via `mxl111sf_tuner_config`; `mxl111sf_calc_phy_tune_regs()`; `mxl1x1sf_tune_rf()`; `mxl111sf_tuner_set_params()`; status/RF-strength getters.
- Dependencies: parent supplies register access/programming and `top_master_ctrl`; uses constants from `mxl111sf-reg.h` and frontend properties from DVB core.
- Integration role: attached by `mxl111sf.c` after one or more frontends are present; also replaces frontend signal-strength reads with tuner RF-power reads.
- Risks: `mxl_phy_tune_rf[]` is a mutable static register script shared across devices; frequency computation truncates to integer MHz*64; unsupported delivery systems or missing bandwidth cause hard failure.
- Study notes: bandwidth code `0/1/6/7/8` is driver-internal and maps ATSC/QAM/DVB-T widths into a single RF-programming path.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-tuner.h`
- Purpose: public attach/config header for the MxL111SF tuner module.
- Important symbols: `enum mxl_if_freq`, `struct mxl111sf_tuner_config`, `mxl111sf_tuner_attach()`.
- Integration role: lets the USB bridge pass IF frequency policy, inversion, and low-level access callbacks into the tuner module.
- Study notes: the enum values are register encodings, not Hz; actual Hz mapping is implemented in `mxl111sf-tuner.c`.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf.c`
- Purpose: top-level DVB-USB-v2 bridge driver for MaxLinear MxL111SF-based Hauppauge devices across DVB-T, ATSC, Mobile-H, and mixed multi-frontend variants.
- Important symbols: `mxl111sf_ctrl_msg()`, `mxl111sf_read_reg()/write_reg()/write_reg_mask()`, `mxl111sf_ctrl_program_regs()`, `get_chip_info()` retry macro, frontend attach families (`mxl111sf_attach_demod`, `mxl111sf_lgdt3305_frontend_attach`, `mxl111sf_lg2160/_lg2161_*`), stream-control helpers for endpoints 4/5/6, and multiple `dvb_usb_device_properties` tables.
- Dependencies: local MxL demod/tuner modules plus external frontends `lgdt3305`, `lg2160`, optional media-controller support, EEPROM parsing, and the custom I2C/GPIO/PHY helpers.
- Integration role: owns the USB transport, chip identification, adapter-wide state, frontend lifecycle wrappers, tuner attach, stream endpoint selection, and USB ID matching.
- Risks: initialization logic is duplicated across many attach paths; `fe_lock` is acquired in `mxl111sf_adap_fe_init()` and only released in the matching sleep callback, so frontend lifecycle ordering matters; some setup failures are intentionally ignored or retried, which can hide board quirks; module params `isoc`, `spi`, and `rfswitch` materially change data path and RF selection.
- Study notes: this driver multiplexes one USB bridge into several logical frontend topologies; endpoint usage is mode-dependent rather than fixed per device family.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf.h`
- Purpose: shared state, logging, helper prototypes, and register-programming abstractions for the MxL111SF driver family.
- Important symbols: `struct mxl111sf_state`, `struct mxl111sf_adap_state`, `struct mxl111sf_reg_ctrl_info`, `mxl_fail()` logging macro, endpoint constants, chip revision constants, and debug macros.
- Integration role: common contract between the bridge, demod, tuner, GPIO, I2C, and PHY modules.
- Risks: `mxl_fail()` behavior depends on header inclusion context and debug macro state; `struct mxl111sf_state` supports up to three frontends and shared transport buffers, so callers must treat it as shared mutable state.
- Study notes: the header doubles as both internal API and cross-module ABI.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/rtl28xxu.c`
- Purpose: large DVB-USB-v2 driver for Realtek RTL2831U/RTL2832U/RTL2832P-class devices, covering USB control transport, I2C bridge, tuner/slave-demod probing, frontend/tuner attachment, power control, PID filtering, remote control, and optional SDR side registration.
- Important symbols: `rtl28xxu_ctrl_msg()`, `rtl28xxu_i2c_xfer()` with three access methods, `rtl2831u_read_config()/rtl2832u_read_config()`, `rtl2831u_frontend_attach()/rtl2832u_frontend_attach()`, `rtl28xxu_tuner_attach()`, `rtl28xxu_power_ctrl()`, `rtl28xxu_frontend_ctrl()`, and the large `rtl28xxu_id_table`.
- Dependencies: many frontend/tuner drivers (`rtl2830`, `rtl2832`, `mn88472`, `mn88473`, `cxd2841er`, `fc0012/13`, `e4000`, `r820t`, `si2168`, `si2157`, etc.), RC core, I2C client creation, and platform registration for `rtl2832_sdr`.
- Integration role: acts as the USB bridge and board-probe layer, then dynamically instantiates demod/tuner/slave-demod subdevices based on detected silicon and board wiring.
- Risks: probe logic actively toggles GPIOs and resets downstream parts; many paths depend on hardcoded ID-register expectations; manual `request_module`/`try_module_get`/detach bookkeeping is easy to break; slave-demod attach failure intentionally degrades functionality instead of failing probe.
- Study notes: I2C handling is the core complexity here: integrated-demod access, legacy I2C, and direct-address I2C are selected per message shape for compatibility and performance.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/rtl28xxu.h`
- Purpose: shared header for the RTL28xxU driver, including register maps, USB command encodings, tuner/slave-demod enums, and per-device state.
- Important symbols: `struct rtl28xxu_dev`, `struct rtl28xxu_req`, `enum rtl28xxu_chip_id`, `enum rtl28xxu_tuner`, command index macros `CMD_*`, and the large SYS/USB/IR register maps.
- Integration role: central contract between the bridge code and attached demod/tuner logic.
- Risks: comment explicitly notes the tuner enum must stay synchronized with the rtl2832 demod driver; `struct rtl28xxu_dev` mixes mutually exclusive platform data via a union, so chip-type discrimination must be correct.
- Study notes: the register map makes clear that RTL2832 IR support is memory-mapped inside the same USB control space, which explains why RC handling lives in the bridge driver.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/usb_urb.c`
- Purpose: generic DVB USB library code for allocating, submitting, reconfiguring, completing, and freeing bulk/isoc URBs for streaming.
- Important symbols: `usb_urb_initv2()`, `usb_urb_submitv2()`, `usb_urb_killv2()`, `usb_urb_reconfig()`, `usb_urb_exitv2()`, and the shared completion handler `usb_urb_complete()`.
- Dependencies: works on `struct usb_data_stream` and `struct usb_data_stream_properties` from the DVB USB core.
- Integration role: reusable transport backend used by device drivers that provide endpoint/packet geometry and a `stream->complete` callback.
- Risks: completion handler resubmits URBs after most statuses, so repeated transient failures can loop; reconfiguration only works if existing buffers are already large enough; all transport-type branching is runtime rather than type-safe.
- Study notes: isoc completion dispatches each frame descriptor individually, while bulk completion forwards the full transfer buffer as one chunk.

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/zd1301.c`
- Purpose: simple DVB-USB-v2 bridge driver for ZyDAS ZD1301 reference hardware.
- Important symbols: `struct zd1301_dev`, `zd1301_ctrl_msg()` over bulk EP4/EP83, register access shims `zd1301_demod_wreg()/rreg()`, `zd1301_frontend_attach()` which registers a platform demod and MT2060 tuner, and `zd1301_streaming_ctrl()`.
- Dependencies: `zd1301_demod` platform driver, `mt2060` I2C tuner, DVB USB core, Linux platform/I2C subsystems.
- Integration role: minimal bridge that turns USB bulk commands into demod register accesses and then delegates nearly all tuning/demod logic to subdevices.
- Risks: `dev->buf` is fixed at 8 bytes and `zd1301_ctrl_msg()` does not check `wlen/rlen` against it; short reply handling is heuristic and assumes a second read fixes 3-byte stub responses.
- Study notes: unlike the larger bridge drivers, this one is intentionally thin and device-specific.

## `sources/bpf-next/drivers/media/usb/dvb-usb/Kconfig`
- Purpose: Kconfig for the legacy `drivers/media/usb/dvb-usb` stack.
- Important symbols/configuration: base `CONFIG_DVB_USB` requires `DVB_CORE`, `USB`, `I2C`, and `RC_CORE`; `CONFIG_DVB_USB_DEBUG` gates extra debug; per-driver options select frontend/tuner subdrivers via `MEDIA_SUBDRV_AUTOSELECT`.
- Integration role: build-time dependency graph for legacy USB DVB drivers such as `a800.c`, `dw2102`, `ttusb2`, `dib0700`, and others.
- Risks: this file is for the older `dvb-usb` framework, not the `dvb-usb-v2` drivers also present in the prompt, so build behavior for the v2 files is defined elsewhere.
- Study notes: useful for understanding why old drivers pull in specific demod/tuner modules automatically.

## `sources/bpf-next/drivers/media/usb/dvb-usb/Makefile`
- Purpose: Makefile for the legacy `dvb-usb` subtree.
- Important symbols/configuration: builds `dvb-usb.o` from common core pieces plus `usb-urb.o`; per-driver object groupings map `CONFIG_DVB_USB_*` to concrete modules like `dvb-usb-a800.o`, `dvb-usb-dw2102.o`, etc.; `ccflags-y` adds include paths for frontends/tuners/common helpers.
- Integration role: ties Kconfig selections to actual module composition in the old framework.
- Risks: the files in `dvb-usb-v2` from this work item are not listed here, so this Makefile only explains the legacy side of the tree.
- Study notes: `usb-urb.o` is shared infrastructure reused by the legacy stack.

## `sources/bpf-next/drivers/media/usb/dvb-usb/a800.c`
- Purpose: legacy DVB-USB driver for the AVerMedia A800 DVB-T receiver, built on older `dvb-usb`/`dibusb` helpers.
- Important symbols: `a800_identify_state()` uses `iManufacturer` to distinguish cold/warm state; `a800_rc_query()` polls a vendor USB control request and emits NEC key events; `a800_properties` defines firmware, frontend/tuner attach callbacks, PID filtering, streaming endpoint, and RC config.
- Dependencies: Cypress FX2 firmware loading, `dibusb` helper frontend/tuner attach paths, RC core, legacy DVB USB core.
- Integration role: board-specific thin layer over generic DiBcom-based helper code.
- Risks: cold/warm detection is heuristic; RC query allocates/free a 5-byte buffer on every poll and only supports NEC-standard keys, dropping NECX/NEC32; power control is a no-op, so board power assumptions are delegated elsewhere.
- Study notes: this is a good contrast with v2 drivers: most device logic is expressed declaratively in `dvb_usb_device_properties`, with little custom bus code.
