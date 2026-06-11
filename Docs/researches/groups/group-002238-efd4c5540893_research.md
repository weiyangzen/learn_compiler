## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-cap.c`
- Purpose: capture-side implementation for the `vivid` V4L2 test driver. It wires vb2 queue ops, format negotiation, crop/compose selection, input/tuner/EDID handling, and synthetic signal behavior for webcam/TV/S-Video/HDMI capture modes.
- Important symbols: `webcam_sizes` / `webcam_intervals` constrain webcam modes; `vivid_vid_cap_qops` exposes the vb2 capture lifecycle; `vivid_update_quality()` and `vivid_get_quality()` synthesize color/gray/noise from routing and TV frequency; `vivid_update_format_cap()` is the central state reset path; `vivid_[g|try|s]_fmt_vid_cap()` implement mp/single-planar format IOCTLs; selection handlers mutate `crop_cap`, `compose_cap`, and `fmt_cap_rect`.
- Dependencies: heavy use of V4L2 core helpers, vb2, test-pattern-generator (`tpg_*`), vivid device state from `struct vivid_dev`, and cross-file helpers such as `vivid_get_format()`, `fmt_sp2mp_func()`, connection helpers, and kthread start/stop routines.
- Integration role: this is the RX side control plane for vivid. It translates current input type and signal mode into buffer layout, colorspace metadata, field mode, timings, and emitted status/events; it also keeps capture controls and source routing synchronized with output instances and EDID/CEC state.
- Risks: lots of state coupling across `input`, `field_cap`, `std_cap`, `dv_timings_cap`, crop/compose rectangles, and control handlers; many `-EBUSY` guards depend on vb2 queue state; capture behavior changes subtly between webcam/scaler/crop/compose paths; HDMI EDID and connected-output updates are easy places for stale cross-instance state.
- Study notes: follow `vivid_update_format_cap()` first, then `try/s_fmt`, then the selection setters. For streaming behavior, pair `vid_cap_*` queue ops with the generator thread code. For tuner emulation, inspect `tv_freq`, `std_signal_mode`, and `dv_timings_signal_mode` branches.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-cap.h`
- Purpose: public capture-side declarations for vivid video capture support.
- Important symbols: exports `vivid_update_quality()`, `vivid_update_format_cap()`, output-connection update helpers, standard string tables, `vivid_vid_cap_qops`, and the capture IOCTL entry points.
- Dependencies: requires `struct vivid_dev`, vb2, and V4L2 types from included kernel headers elsewhere.
- Integration role: shared contract between capture implementation and other vivid compilation units.
- Risks: the extern arrays `vivid_standard[]` and `vivid_ctrl_standard_strings[]` must stay synchronized, matching the comment in the `.c`.
- Study notes: use this header as the index of capture-facing operations; actual policy lives in `vivid-vid-cap.c`.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-common.c`
- Purpose: shared video helpers used by vivid capture/output paths: format table, DV timings capability, loopback/source-change logic, planar conversion helpers, selection sanitization, and common V4L2 IOCTL utilities.
- Important symbols: `vivid_dv_timings_cap` defines supported BT timings; `vivid_formats[]` is the core pixel-format inventory, including single- and multi-planar variants plus per-format metadata (`bit_depth`, `vdownsampling`, `alpha_mask`, `can_do_overlay`); `vivid_get_format()` filters by `dev->multiplanar`; `fmt_sp2mp()` / `fmt_sp2mp_func()` bridge single-plane IOCTLs to the mp implementations.
- Dependencies: vivid core state, V4L2 timing/rect/event helpers, global routing arrays like `vivid_ctrl_hdmi_to_output_instance`.
- Integration role: central data/model layer for vivid video IOCTLs; capture/output files depend on it for valid format lookup, timings, and source-change notifications.
- Risks: `vivid_input_is_connected_to()` dereferences global instance/index tables and assumes they are coherent; `vivid_vid_can_loop()` requires strict format/field/size equality, so many seemingly similar routes will intentionally fail loopback.
- Study notes: the `vivid_formats[]` table is the main ABI-relevant source for bytes-per-line/plane counts and CSC capability flags; compare with `vivid_enum_fmt_vid()` to see what userspace can discover.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-common.h`
- Purpose: declarations for vivid shared video helpers.
- Important symbols: `fmtfunc` callback type, `fmt_sp2mp[_func]`, `vivid_dv_timings_cap`, format/routing helpers, source-change emitters, selection adjustment, and shared IOCTL handlers (`vidioc_g_std`, `vidioc_g_dv_timings`, `vidioc_g_edid`, etc.).
- Dependencies: relies on vivid-specific structs plus V4L2 core types.
- Integration role: common interface consumed by both capture and output code.
- Risks: broad header surface means subtle behavior is spread across files; call sites need to know whether helpers are RX/TX sensitive (`video_devdata(file)->vfl_dir` checks in the implementation).
- Study notes: useful map of which operations are intentionally shared versus direction-specific.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-out.c`
- Purpose: output-side counterpart to `vivid-vid-cap.c`, implementing vb2 output queue ops, output format negotiation, crop/compose/overlay/fbuf handling, output selection, audio output selection, standards/timings, and source-change propagation to connected inputs.
- Important symbols: `vivid_vid_out_qops`; `vivid_update_format_out()` as the main output reset path; `vivid_[g|try|s]_fmt_vid_out()` for multi-planar negotiation; overlay/fbuf handlers (`vidioc_*_overlay`, `vivid_vid_out_g_fbuf`, `vivid_vid_out_s_fbuf`); `vidioc_subscribe_event()` handles source-change subscriptions for RX devices.
- Dependencies: vivid common helpers, vivid OSD/framebuffer state, vb2, timing helpers, and generator thread start/stop functions.
- Integration role: TX-side control/data-plane configuration. It updates sink geometry/colorspace, enforces output-side crop/compose/scaling rules, and notifies connected capture instances when output changes can affect loopback/source state.
- Risks: busy-queue exceptions are asymmetric: colorspace may be changed while streaming, but geometry/pixelformat/field may not; crop/compose scaling math uses `factor` for fielded formats and is easy to misread; output overlay enablement depends on `fmt_out->can_do_overlay`.
- Study notes: compare with capture path to see mirrored logic and intentional differences, especially around busy-stream behavior and overlay/fbuf support.

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-vid-out.h`
- Purpose: output-side declarations for vivid video output support.
- Important symbols: exports `vivid_vid_out_qops`, `vivid_update_format_out()`, output format/selection/overlay/fbuf/audio/output/timings entry points.
- Dependencies: vivid device state plus V4L2/vb2 types.
- Integration role: header contract for TX-facing vivid modules.
- Risks: like the capture header, it exposes many IOCTL entry points but no policy; synchronization assumptions live in the `.c`.
- Study notes: use alongside `vivid-vid-cap.h` to see capture/output symmetry.

## `sources/bpf-next/drivers/media/tuners/Kconfig`
- Purpose: Kconfig menu for media tuner drivers and the umbrella `MEDIA_TUNER` symbol.
- Important symbols/configuration: `MEDIA_TUNER` depends on media support plus `I2C`; it auto-selects several tuner subdrivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled. Each concrete tuner has its own `config MEDIA_TUNER_*` tristate, dependencies, and occasional `select` edges (`REGMAP_I2C`, `BITREVERSE`, related tuner combos).
- Dependencies: global media subsystem Kconfig symbols such as `MEDIA_SUPPORT`, `VIDEO_DEV`, `SPI`, `I2C`, `MEDIA_HIDE_ANCILLARY_SUBDRV`.
- Integration role: build-time gatekeeper controlling which tuner objects from `drivers/media/tuners/Makefile` are compiled and whether attach stubs resolve to real implementations.
- Risks: auto-selected ancillary drivers may appear without explicit user selection; combo tuners (`TDA8290`) pull in additional subdrivers.
- Study notes: for any tuner file below, start here to confirm compile dependencies and whether it expects I2C, SPI, or VIDEO_DEV control support.

## `sources/bpf-next/drivers/media/tuners/Makefile`
- Purpose: build mapping from `CONFIG_MEDIA_TUNER_*` symbols to tuner objects.
- Important symbols/configuration: alphabetical `obj-$(CONFIG_...) += ...` list; `ccflags-y` adds the DVB frontends include path; `tda18271-objs` is a composite object.
- Dependencies: directly coupled to Kconfig symbol names and source filenames.
- Integration role: kernel build glue; determines object linkage and multi-object module composition.
- Risks: comment explicitly requires alphabetical sort by Kconfig name; drift between Kconfig and Makefile can silently orphan a driver.
- Study notes: use this file to locate the canonical object name and whether a driver is single-source or split.

## `sources/bpf-next/drivers/media/tuners/e4000.c`
- Purpose: Elonics E4000 silicon tuner driver with both DVB tuner ops and optional V4L2 subdev/control integration.
- Important symbols: `e4000_init()`, `e4000_sleep()`, `e4000_set_params()` program PLL, LNA/IF filters, band selection, and DC offset calibration; V4L2 control handlers expose bandwidth and manual/auto gain knobs plus PLL lock; `e4000_probe()` allocates state, verifies chip ID `0x40`, installs tuner ops, and optionally subdev controls.
- Dependencies: `regmap` over I2C, tables from `e4000_priv.h`, DVB frontend property cache, optional `CONFIG_VIDEO_DEV` for V4L2 controls/subdev ops.
- Integration role: attach-time tuner backend for demods/frontends; provides runtime tuning and optional userspace-visible RF-tuner controls.
- Risks: `e4000_standby()` calls `e4000_sleep()` and then `e4000_set_params()` while `active` is false, so the latter becomes a no-op; calibration logic is register-sequence heavy with many early exits; lookup tables strictly bound supported freq/bandwidth ranges.
- Study notes: the PLL path is the key algorithmic section; pair it with `e4000_pll_lut`, `e400_lna_filter_lut`, and `e4000_if_filter_lut` from the private header.

## `sources/bpf-next/drivers/media/tuners/e4000.h`
- Purpose: public configuration header for E4000 attachment via platform data.
- Important symbols: `struct e4000_config` carries `struct dvb_frontend *fe` and reference `clock`.
- Dependencies: only `dvb_frontend.h`.
- Integration role: passed through `client->dev.platform_data` into `e4000_probe()`.
- Risks: no validation in the header; the probe code assumes `platform_data` and `fe` are present.
- Study notes: minimal ABI surface; all hardware policy is private.

## `sources/bpf-next/drivers/media/tuners/e4000_priv.h`
- Purpose: private E4000 state and register-programming lookup tables.
- Important symbols: `struct e4000_dev` stores I2C/regmap, frontend/subdev/control state, active flag, and tuned frequency/bandwidth; tables `e4000_pll_lut`, `e400_lna_filter_lut`, `e4000_band_lut`, `e4000_if_filter_lut`, `e4000_if_gain_lut` drive most tuning decisions.
- Dependencies: regmap, V4L2 controls/subdev, math64 helpers.
- Integration role: data model consumed by `e4000.c`.
- Risks: tuning behavior is table-defined, so wrong table entries would manifest as silent RF misprogramming; note the typo-like table name `e400_lna_filter_lut` versus `e4000_*`.
- Study notes: this file is the authoritative source for band/frequency segmentation.

## `sources/bpf-next/drivers/media/tuners/fc0011.c`
- Purpose: Fitipower FC0011 DVB tuner driver using raw I2C transactions and frontend callbacks for power/reset.
- Important symbols: register enum and bit masks define the wire protocol; `fc0011_set_params()` computes PLL dividers (`FA`, `FP`, `XIN`), bandwidth flags, VCO selection, and retries VCO calibration/reset up to three times; `fc0011_attach()` installs `fc0011_tuner_ops`.
- Dependencies: frontend callback contract from `fc0011.h`, plain `i2c_transfer`, DVB property cache.
- Integration role: lightweight attach-style tuner backend, no regmap/V4L2 subdev layer.
- Risks: initialization hard-fails if `fe->callback` is absent; bandwidth support is effectively 6/7/8 MHz with a warning-and-fallback path; several calibration branches rewrite VCO select after reading measured values, so sequencing matters.
- Study notes: compared to newer regmap-based drivers, this one exposes the hardware algorithm more directly; follow the cached `regs[]` programming order.

## `sources/bpf-next/drivers/media/tuners/fc0011.h`
- Purpose: public FC0011 attachment/configuration header.
- Important symbols: `struct fc0011_config { u8 i2c_address; }`, callback command enum (`POWER`, `RESET`), and `fc0011_attach()` or its disabled stub.
- Dependencies: DVB frontend types and `CONFIG_MEDIA_TUNER_FC0011`.
- Integration role: frontend-facing attachment API.
- Risks: attach stub logs and returns `NULL` when disabled; callers must handle that.
- Study notes: callback commands are essential because the `.c` implementation relies on them for chip bring-up.

## `sources/bpf-next/drivers/media/tuners/fc0012-priv.h`
- Purpose: private state for FC0012.
- Important symbols: `struct fc0012_priv` stores I2C adapter, config pointer, and last frequency/bandwidth.
- Dependencies: the public config type from `fc0012.h`.
- Integration role: minimal private container for the FC0012 driver.
- Risks: no cached register image or locking; state is intentionally sparse.
- Study notes: most FC0012 policy is in `fc0012.c`, not here.

## `sources/bpf-next/drivers/media/tuners/fc0012.c`
- Purpose: Fitipower FC0012 DVB tuner driver.
- Important symbols: `fc0012_init()` writes a fixed startup register script customized by xtal, dual-master, and loop-through settings; `fc0012_set_params()` computes divider/multiplier settings, VCO selection, bandwidth bits, and calibration retries; `fc0012_get_rf_strength()` derives a synthetic strength from AGC/LNA registers.
- Dependencies: raw I2C, demod I2C-gate hooks, config fields from `fc0012.h`, common crystal enum from `fc001x-common.h`.
- Integration role: attach-style tuner backend for DVB-T only in visible code (`SYS_DVBT` enforced).
- Risks: unsupported delivery systems return `-EINVAL`; VCO threshold heuristics depend on literal constants; many paths assume the demod I2C gate is available and correctly toggled.
- Study notes: compare with FC0013 to see the closely related algorithm and where FC0013 adds VHF/UHF/GPS path control.

## `sources/bpf-next/drivers/media/tuners/fc0012.h`
- Purpose: public FC0012 configuration/attach header.
- Important symbols: `struct fc0012_config` contains I2C address, xtal selection, `dual_master`, `loop_through`, and `clock_out`; `fc0012_attach()` or disabled stub.
- Dependencies: DVB frontend and `fc001x-common.h`.
- Integration role: compile-time/public API for integrating FC0012 with demod drivers.
- Risks: fallback stub only warns; delivery-system limitations are not expressed in the type.
- Study notes: xtal and loop-through options directly change register defaults in `fc0012_init()`.

## `sources/bpf-next/drivers/media/tuners/fc0013-priv.h`
- Purpose: private FC0013 state plus legacy logging macros.
- Important symbols: `struct fc0013_priv` with adapter/address, `dual_master`, `xtal_freq`, and last frequency/bandwidth; custom `err/info/warn` macros wrap `printk`.
- Dependencies: none beyond kernel logging and common xtal enum usage in the `.c`.
- Integration role: state holder for the FC0013 driver.
- Risks: local macro names `err/info/warn` are very generic and can collide stylistically with broader kernel conventions.
- Study notes: unlike FC0012, this private header also defines the driver’s logging style.

## `sources/bpf-next/drivers/media/tuners/fc0013.c`
- Purpose: Fitipower FC0013 DVB tuner driver, similar to FC0012 but with additional VHF/UHF/GPS path handling.
- Important symbols: `fc0013_set_vhf_track()` selects tracking bands via register `0x1d`; `fc0013_set_params()` switches RF path by frequency, computes PLL/divider settings, writes bandwidth bits for DVB-T, and performs VCO calibration/reselection; `fc0013_get_rf_strength()` mirrors FC0012’s AGC-based strength estimate.
- Dependencies: raw I2C, demod I2C gate, frontend callback `FC_FE_CALLBACK_VHF_ENABLE`, common xtal enum.
- Integration role: attach-style tuner backend for a wider frequency range than FC0012, including GPS-band-related switching logic.
- Risks: only DVB-T is accepted; the RF-path configuration before PLL programming is frequency sensitive and register-order dependent; attach does not probe chip ID, so identification is weaker than FC0012.
- Study notes: the visible attach path trusts caller wiring more than FC0012; the most distinctive code is the VHF/UHF/GPS filter switching before PLL setup.

## `sources/bpf-next/drivers/media/tuners/fc0013.h`
- Purpose: public FC0013 attachment header.
- Important symbols: `fc0013_attach(fe, i2c, i2c_address, dual_master, xtal_freq)` and the disabled stub.
- Dependencies: DVB frontend and `fc001x-common.h`.
- Integration role: compact API for demod drivers to instantiate FC0013 without a config struct.
- Risks: parameter list is less self-describing than the FC0012 struct-based API; stub only logs a warning.
- Study notes: call signature directly mirrors fields stored in `struct fc0013_priv`.

## `sources/bpf-next/drivers/media/tuners/fc001x-common.h`
- Purpose: shared enums for FC0012/FC0013.
- Important symbols: `enum fc001x_xtal_freq` and callback command `FC_FE_CALLBACK_VHF_ENABLE`.
- Dependencies: none.
- Integration role: common ABI between tuner drivers and their demod/frontend host.
- Risks: only one callback command is defined, so any broader frontend coordination must live elsewhere.
- Study notes: small but central for understanding crystal-rate branches in both FC0012 and FC0013.

## `sources/bpf-next/drivers/media/tuners/fc2580.c`
- Purpose: FCI FC2580 tuner driver with DVB tuner ops and optional V4L2 subdev bandwidth control.
- Important symbols: `fc2580_set_params()` programs fractional-N PLL, per-frequency register templates, IF filter values, and a small lock-poll loop; `fc2580_init()` writes a startup script; `fc2580_probe()` verifies chip IDs `0x56`/`0x5a`, sets default clock, installs tuner ops, and optionally subdev controls.
- Dependencies: regmap/I2C, lookup tables from `fc2580_priv.h`, optional `CONFIG_VIDEO_DEV`.
- Integration role: regmap-based tuner backend for DVB and optionally V4L2 RF tuner control APIs.
- Risks: comment notes multi-register auto-increment is unavailable, so writes are intentionally single-register; tuning relies heavily on large LUTs and literal register sequences; `fc2580_wr_reg_ff()` silently skips `0xff` fields by convention.
- Study notes: the IF-filter calibration loop around registers `0x2e/0x2f` is the most hardware-specific runtime logic.

## `sources/bpf-next/drivers/media/tuners/fc2580.h`
- Purpose: public platform-data header for FC2580.
- Important symbols: `struct fc2580_platform_data` with `clk`, `dvb_frontend`, and callback `get_v4l2_subdev`.
- Dependencies: DVB frontend, V4L2 subdev, I2C.
- Integration role: `client->dev.platform_data` contract for the probe routine.
- Risks: probe assumes platform data exists and contains a frontend pointer.
- Study notes: this driver exposes its V4L2 subdevice back to the host through a callback rather than a global registry.

## `sources/bpf-next/drivers/media/tuners/fc2580_priv.h`
- Purpose: private FC2580 state plus initialization/tuning LUTs.
- Important symbols: `struct fc2580_dev`, init register script `fc2580_init_reg_vals[]`, PLL table `fc2580_pll_lut[]`, IF filter table, and large frequency-to-register template table `fc2580_freq_regs_lut[]`.
- Dependencies: regmap, V4L2 controls/subdev, math64.
- Integration role: data definitions driving almost all register programming in `fc2580.c`.
- Risks: `0xff` means “don’t care” only in the frequency-register table and only via the specialized writer; misuse elsewhere would be wrong.
- Study notes: this header is the real hardware tuning database; the `.c` mostly selects entries and writes them.

## `sources/bpf-next/drivers/media/tuners/it913x.c`
- Purpose: platform-driver tuner implementation for ITE IT913X, using a shared demod `regmap` rather than direct tuner I2C.
- Important symbols: `it913x_init()` derives clock mode, crystal parameters, `fn_min`, and IQ calibration from demod registers; `it913x_sleep()` powers down tuner-related blocks with role-dependent behavior; `it913x_set_params()` computes divider, calibration, LNA band, and bandwidth writes from requested frequency/bandwidth.
- Dependencies: `platform_device`, shared `regmap`, frontend property cache, platform data from `it913x.h`.
- Integration role: tuner sidecar attached to an AF9033-like demod environment; it populates `fe->ops.tuner_ops` during platform probe.
- Risks: visible code only accepts already-active tuner state; role-dependent sleep path avoids fully sleeping a dual-master due to slave communication loss; register addressing uses large absolute addresses, so correct regmap backing is critical.
- Study notes: unlike the other tuners, this is tightly coupled to a companion demod register map and chip revision (`AX` vs `BX`).

## `sources/bpf-next/drivers/media/tuners/it913x.h`
- Purpose: public platform-data definition for IT913X.
- Important symbols: `struct it913x_platform_data` with `regmap`, `fe`, and 2-bit `role`; role constants `IT913X_ROLE_SINGLE`, `IT913X_ROLE_DUAL_MASTER`, `IT913X_ROLE_DUAL_SLAVE`.
- Dependencies: DVB frontend and external `struct regmap`.
- Integration role: host-to-platform-driver handoff for `it913x_probe()`.
- Risks: role is bitfield-sized and semantically important for sleep behavior.
- Study notes: this header exposes the tight demod/tuner integration model clearly.

## `sources/bpf-next/drivers/media/tuners/m88rs6000t.c`
- Purpose: tuner driver for the internal tuner inside Montage M88RS6000, using regmap/I2C and programming both tuner and demod clocking.
- Important symbols: `m88rs6000t_set_demod_mclk()` computes demod/TS clocks from symbol rate and delivery system; `m88rs6000t_set_pll_freq()` is the main LO/divider programming path; `m88rs6000t_set_bb()` chooses baseband LPF width; `m88rs6000t_set_params()` ties them together and pulses register `0x00`; `m88rs6000t_get_rf_strength()` synthesizes strength from multiple gain registers.
- Dependencies: regmap, DVB frontend property cache, config struct from `m88rs6000t.h`.
- Integration role: probe-time attached tuner backend for the M88RS6000 demod/tuner combo.
- Risks: strong coupling between tuner PLL programming and demod mclk setup; many literal register writes with timing delays; RF strength formula uses large hard-coded gain tables.
- Study notes: this file is half tuner, half demod-clock companion logic; understanding `set_demod_mclk()` is essential for symbol-rate-sensitive behavior.

## `sources/bpf-next/drivers/media/tuners/m88rs6000t.h`
- Purpose: public config header for M88RS6000 internal tuner.
- Important symbols: `struct m88rs6000t_config { struct dvb_frontend *fe; }`.
- Dependencies: DVB frontend.
- Integration role: minimal platform-data contract for `m88rs6000t_probe()`.
- Risks: very thin API, so all assumptions are implicit in the probe code.
- Study notes: the simplicity reflects that this tuner is expected to live only with its paired frontend.

## `sources/bpf-next/drivers/media/tuners/max2165.c`
- Purpose: Maxim MAX2165 silicon tuner driver using raw I2C and classic DVB attach style.
- Important symbols: low-level register helpers plus `max2165_mask_write_reg()`; `max2165_read_rom_table()` loads calibration/config fields from on-chip ROM; `fixpt_div32()` computes integer/fractional PLL components; `max2165_set_rf()` programs NDIV and tracking filter settings; `max2165_init()` writes startup defaults and reads ROM-derived config.
- Dependencies: raw I2C, optional demod `i2c_gate_ctrl`, private register definitions in `max2165_priv.h`, module parameter `debug`.
- Integration role: attach-time tuner backend exposing basic tune/get operations and debug status reads.
- Risks: `max2165_set_params()` only accepts 7 or 8 MHz bandwidths but stores `priv->frequency` rather than `priv->bandwidth`; `get_bandwidth()` returns `priv->bandwidth`, which is never updated in visible code; status path currently always reports `lock_status = 0`.
- Study notes: this driver is notable for reading calibration data from ROM and for its custom fixed-point divider helper.

## `sources/bpf-next/drivers/media/tuners/max2165.h`
- Purpose: public MAX2165 attach/config header.
- Important symbols: `struct max2165_config` with `i2c_address` and oscillator clock in MHz; `max2165_attach()` or disabled stub.
- Dependencies: DVB frontend/I2C forward declarations and Kconfig reachability.
- Integration role: external API for demod drivers instantiating the tuner.
- Risks: accepted oscillator values are documented in a comment only, not type-checked.
- Study notes: the oscillator setting feeds directly into `max2165_set_osc()` and RF divider math.

## `sources/bpf-next/drivers/media/tuners/max2165_priv.h`
- Purpose: private MAX2165 register map and per-device cached state.
- Important symbols: register address macros, `struct max2165_priv`, and ROM-derived filter/notch configuration fields.
- Dependencies: public `max2165_config`.
- Integration role: state and constants consumed by `max2165.c`.
- Risks: driver correctness depends on these register constants matching hardware docs; there is no stronger abstraction.
- Study notes: useful quick reference when following the register programming sequence.

## `sources/bpf-next/drivers/media/tuners/mc44s803.c`
- Purpose: Freescale MC44S803 broadband tuner driver using 24-bit register words over I2C.
- Important symbols: `mc44s803_writereg()` / `mc44s803_readreg()` serialize the chip’s packed register format; `mc44s803_init()` performs reset, oscillator/power, mixer, circuit-adjust, digtune, and AGC setup; `mc44s803_set_params()` computes the two LO stages from RF/IF constants and writes divider/tune values; `mc44s803_attach()` probes ID register `0x14`.
- Dependencies: raw I2C, demod I2C-gate control, dense bitfield macros from `mc44s803_priv.h`.
- Integration role: classic attach-style tuner backend with explicit two-stage frequency conversion model.
- Risks: register packing is macro-heavy and easy to misencode; attach/probe logic is described by the comment itself as “hasty”; no sleep implementation is provided.
- Study notes: understanding the `MC44S803_REG_SM/MS` macros is necessary before reading the init/tune paths.

## `sources/bpf-next/drivers/media/tuners/mc44s803.h`
- Purpose: public MC44S803 attach/config header.
- Important symbols: `struct mc44s803_config` with `i2c_address` and `dig_out`; `mc44s803_attach()` or disabled stub.
- Dependencies: forward declarations and Kconfig reachability.
- Integration role: frontend-facing instantiation API.
- Risks: `dig_out` meaning is hardware-specific and only becomes clear in the circuit-adjust register programming.
- Study notes: very small header; the private header carries the important protocol detail.

## `sources/bpf-next/drivers/media/tuners/mc44s803_priv.h`
- Purpose: private protocol description for MC44S803: register numbers, bit masks/shifts, IF constants, and driver-private state.
- Important symbols: RF/IF constants (`MC44S803_OSC`, `MC44S803_IF1`, `MC44S803_IF2`), register IDs, field masks, `MC44S803_REG_SM/MS` helpers, and `struct mc44s803_priv`.
- Dependencies: public config type.
- Integration role: the encoding/decoding layer that makes the `.c` register programming possible.
- Risks: extensive macro use hides the actual wire layout; mistakes here would corrupt every register transaction.
- Study notes: treat this as the mini datasheet embedded in code; read it before the implementation.
