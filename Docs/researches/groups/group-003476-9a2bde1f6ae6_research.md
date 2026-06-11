## `sources/bpf-next/drivers/video/backlight/pandora_bl.c`
Purpose: Pandora-specific backlight driver that drives a TWL4030 PWM output feeding a TPS61161 LED driver. The core path is `pandora_backlight_update_status()`, which clamps user brightness into a hardware-supported `[MIN_VALUE, MAX_VALUE]` window and sequences PWM clock/output enable/disable with `twl_i2c_*()` accesses.

Important symbols/config: `MIN_VALUE`, `MAX_VALUE`, `MAX_USER_VALUE`, and `struct pandora_private { old_state; }` implement the off/on transition policy, including the “start at max duty to calibrate” quirk and a post-enable `usleep_range()` to avoid accidental one-wire digital-mode detection. Integration is via a simple `platform_driver` named `"pandora-backlight"` and the Linux backlight core with `BL_CORE_SUSPENDRESUME`.

Dependencies/risks/study notes: depends on the TWL MFD/I2C register API and the generic backlight class. Probe programs PWM period/phase, registers the backlight, sets default full brightness, then muxes the pin to PWM. All `twl_i2c_read_u8()` / `write_u8()` results are ignored, so I/O failures would silently desynchronize software state from hardware.

## `sources/bpf-next/drivers/video/backlight/platform_lcd.c`
Purpose: generic platform LCD power wrapper that exposes a `struct lcd_device` and forwards power changes to board-supplied callbacks. `platform_lcd_set_power()` translates LCD core power states plus suspend state into a binary on/off `lcd_power` for `pdata->set_power()`.

Important symbols/config: `struct platform_lcd`, `struct plat_lcd_data`, `platform_lcd_ops`, and `platform_lcd_controls_device()` are the main integration points. Probe requires platform data, optionally calls `pdata->probe()`, registers an LCD device named after the platform device, and initializes it to `LCD_POWER_REDUCED`.

Dependencies/risks/study notes: depends on `<video/platform_lcd.h>` platform data and the LCD class, not DT parsing. PM sleep hooks just flip `suspended` and reissue `platform_lcd_set_power()` with the remembered logical state. There is no validation around `pdata->set_power()` semantics, and callback failures cannot be reported because the callback is `void`.

## `sources/bpf-next/drivers/video/backlight/pwm_bl.c`
Purpose: generic PWM-based backlight driver supporting platform data or DT, optional enable GPIO, optional regulator, and nonlinear brightness tables. `pwm_backlight_update_status()` is the core runtime path: compute duty cycle, apply PWM state, power the rail/GPIO on or off, and invoke optional board hooks.

Important symbols/config: `struct pwm_bl_data`, `compute_duty_cycle()`, `pwm_backlight_parse_dt()`, `pwm_backlight_brightness_default()`, and the CIE1931 helpers define how brightness levels are mapped. DT properties handled here include `brightness-levels`, `default-brightness-level`, `num-interpolated-steps`, `post-pwm-on-delay-ms`, and `pwm-off-delay-ms`.

Dependencies/integration role: integrates PWM, regulator, GPIO consumer APIs, the backlight class, and OF matching for `"pwm-backlight"`. Probe resolves the hardware resources, normalizes PWM state, derives `props.scale` from the table shape, registers a backlight device, and seeds initial power state using observed GPIO/regulator/PWM status.

Risks/study notes: `pwm_apply_might_sleep()` return values are ignored in `update_status()`, suspend, shutdown, and remove, so hardware-apply failures do not propagate. Initial-state sync assumes the optional enable GPIO path is safe to drive back into the observed state. Boards without regulator/GPIO intentionally keep PWM enabled at zero-duty to force an inactive output level, which is subtle and worth tracing when debugging “off but still on” behavior.

## `sources/bpf-next/drivers/video/backlight/qcom-wled.c`
Purpose: Qualcomm WLED backlight driver for hardware generations 3, 4, and 5, with per-version register layouts, DT-driven configuration, fault IRQ handling, and automatic string detection. The central runtime path is `wled_update_status()`, which writes brightness, toggles sync, and enables/disables the module under a mutex.

Important symbols/config: `struct wled`, `struct wled_config`, the `wled*_setup()` families, `wled_configure()`, and the `wled_set_brightness` / `wled_cabc_config` / `wled_sync_toggle` function pointers capture most of the variability. DT parsing translates human-readable values like `qcom,current-boost-limit`, `qcom,ovp-millivolt`, `qcom,current-limit-microamp`, `qcom,enabled-strings`, `qcom,modulator-sel`, and `qcom,cabc-sel` into register-field indices.

Dependencies/integration role: depends on regmap, OF resource address parsing, delayed work, threaded IRQs, and the backlight class. Match data encodes the WLED version; setup then configures register defaults, brightness width, sink routing, CABC, short protection, and optional automatic string detection based on OVP fault handling.

Risks/study notes: `wled_probe()` never stores driver data with `platform_set_drvdata()`, but `wled_remove()` dereferences `platform_get_drvdata(pdev)`, which is a visible lifecycle bug. `wled5_ovp_delay()` appears to branch backward on `regmap_read()` success vs. failure, using `val` on error and a fallback delay on success. More broadly, this file has a lot of stateful multi-register sequencing, so partial setup failures can leave hardware in a mixed configuration.

## `sources/bpf-next/drivers/video/backlight/rave-sp-backlight.c`
Purpose: backlight shim for the RAVE SP controller, translating Linux backlight state into a single `RAVE_SP_CMD_SET_BACKLIGHT` command. `rave_sp_backlight_update_status()` maps logical power plus brightness into a byte where `BIT(7)` enables the LCD and the low bits carry intensity.

Important symbols/config: `RAVE_SP_BACKLIGHT_LCD_EN`, the fixed `rave_sp_backlight_props` (`type = BACKLIGHT_PLATFORM`, max 100, default 50), and `rave_sp_exec()` are the key pieces. Probe registers a backlight device and conditionally pushes an initial hardware state if the node is not referenced by a phandle.

Dependencies/integration role: depends on the `rave-sp` MFD protocol and the backlight core, with OF matching on `"zii,rave-sp-backlight"`. This is a thin command wrapper, not a policy-heavy driver.

Risks/study notes: update code fetches `struct rave_sp *` through `dev_get_drvdata(&bd->dev)` instead of `bl_get_data()`, so it relies on backlight-core device driver-data placement rather than the usual typed accessor. Probe also assumes `dev->of_node` exists when reading `phandle`. There is no separate brightness table or register readback path.

## `sources/bpf-next/drivers/video/backlight/rt4831-backlight.c`
Purpose: Richtek RT4831 backlight driver built around a parent regmap and firmware properties. It exposes a linear raw backlight, writing a 11-bit brightness split across `RT4831_REG_BLDIML`/`RT4831_REG_BLDIMH` and toggling `RT4831_BLEN_MASK`.

Important symbols/config: register/mask definitions (`RT4831_REG_BLCFG`, `RT4831_REG_ENABLE`, `RT4831_BLDIM*`, `RT4831_BLOVP_*`, `RT4831_BLOCP_*`) and `rt4831_parse_backlight_properties()` drive most behavior. Common properties are `max-brightness` and `default-brightness`; vendor properties include `richtek,pwm-enable`, `richtek,bled-ovp-sel`, `richtek,bled-ocp-microamp`, and mandatory `richtek,channel-use`.

Dependencies/integration role: depends on a parent regmap, device property APIs, DT binding constants, and the backlight class. Probe parses and programs the device before registering the backlight, then calls `backlight_update_status()` to push the default state.

Risks/study notes: brightness encoding is hardware-specific: user brightness `1..2048` becomes register value `0..2047`, while `0` means off. Property parsing is fairly strict, and missing `richtek,channel-use` is fatal. Update does not rollback if the brightness write succeeds but the final enable-bit update fails.

## `sources/bpf-next/drivers/video/backlight/sky81452-backlight.c`
Purpose: Skyworks SKY81452 backlight driver that programs brightness/current-sink enables over regmap and exposes fault/open/short diagnostics via sysfs. `sky81452_bl_update_status()` writes brightness to `REG0` and enables/disables sink channels through `REG1`.

Important symbols/config: `struct sky81452_bl_platform_data`, `sky81452_bl_parse_dt()`, `sky81452_bl_init_device()`, and the manual sysfs attributes `enable`, `open`, `short`, and `fault`. DT properties include `skyworks,ignore-pwm`, `skyworks,dpwm-mode`, `skyworks,phase-shift`, `led-sources`, `skyworks,short-detection-threshold-volt`, and `skyworks,current-limit-mA`.

Dependencies/integration role: depends on regmap, GPIO descriptors, OF parsing, and the backlight class. Probe parses config, initializes `REG2`, registers the backlight, then creates a custom sysfs attribute group.

Risks/study notes: the DT-parsed `pdata` is local to probe, but `sky81452_bl_update_status()` and `sky81452_bl_remove()` later fetch platform data from the device, so the DT path looks internally inconsistent. `led-sources` parsing uses `while (--num_entry)`, which can skip element 0 and mishandle single-entry arrays. The sysfs string-building code is older style (`sprintf`/`strcat`) and worth reviewing if touched.

## `sources/bpf-next/drivers/video/backlight/tdo24m.c`
Purpose: SPI LCD driver for Toppoly TDO24M/TDO35S panels using hardcoded command tables for reset, power, VGA/QVGA pass-through, and timing transfer modes. It exposes an `lcd_device` and supports power and mode switching through panel-specific serialized command writes.

Important symbols/config: `CMD0/CMD1/CMD2`, the various `lcd_*` command arrays, `tdo24m_writes()`, `tdo24m_adj_mode()`, `tdo35s_adj_mode()`, and `tdo24m_power()`. Probe chooses the panel model from `struct tdo24m_platform_data` or defaults to `TDO24M`, then sets SPI mode 3, allocates a 4-byte transmit buffer, and registers the LCD class device.

Dependencies/integration role: depends on SPI, the LCD class, and the `spi/tdo24m.h` model enum. It powers the panel on in probe and powers it off on suspend/remove/shutdown.

Risks/study notes: several higher-level callers ignore `tdo24m_writes()` return codes, so failures in the middle of a mode or power sequence can be lost. The resolution-to-mode heuristic in `tdo24m_set_mode()` treats either `xres == 640` or `xres == 480` as VGA, which is simple but loose. This file is almost entirely a command-sequence definition layer.

## `sources/bpf-next/drivers/video/backlight/tps65217_bl.c`
Purpose: backlight driver for the TPS65217 PMIC WLED block, controlling current level selection, PWM dimming frequency, enable, and brightness registers. `tps65217_bl_update_status()` writes brightness to `TPS65217_REG_WLEDCTRL2` and conditionally enables/disables the current sink through `TPS65217_REG_WLEDCTRL1`.

Important symbols/config: `struct tps65217_bl`, `tps65217_bl_enable()`, `tps65217_bl_disable()`, `tps65217_bl_hw_init()`, and the DT parser for `isel`, `fdim`, and `default-brightness`. The hardware-init path first disables the block, then selects `ISET1`/`ISET2` and programs the PWM dimming frequency bits.

Dependencies/integration role: depends on the TPS65217 MFD register helper API and the backlight class, registering as platform child `"tps65217-bl"`. The backlight exposes a 0..100 brightness range and uses `BL_CORE_SUSPENDRESUME`.

Risks/study notes: the non-OF stub for `tps65217_bl_parse_dt()` returns `NULL`, but `tps65217_bl_probe()` unconditionally passes `pdata` into `tps65217_bl_hw_init()` and later reads `pdata->dft_brightness`, so the non-DT path is visibly unsafe. There is no separate remove/shutdown hook; the code relies on backlight core state and devm-managed resources.

## `sources/bpf-next/drivers/video/backlight/vgg2432a4.c`
Purpose: panel-specific init layer for a VGG2432A4 LCD using the generic ILI9320 controller framework. The main work is `vgg2432a4_lcd_init()`, which pushes several fixed register tables, timing values from `struct ili9320_platdata`, and gamma/power/display configuration.

Important symbols/config: `vgg_init0`, `vgg_init1`, `vgg_init2`, `vgg_gamma`, and `struct ili9320_client vgg2432a4_client`. Probe/remove/shutdown are thin wrappers around `ili9320_probe_spi()`, `ili9320_remove()`, and `ili9320_shutdown()`.

Dependencies/integration role: depends on SPI plus the shared `ili9320` helpers and headers. This file is effectively a hardware bring-up script tied to one panel model, while generic transport/lifecycle logic lives in the ili9320 core.

Risks/study notes: many standalone `ili9320_write()` calls after the early table writes do not check return values, so partial initialization failures can be silent. The visible configuration surface is platdata-driven (`display*`, `rgb_if*`, sizes, interface fields), not DT-driven.

## `sources/bpf-next/drivers/video/backlight/wm831x_bl.c`
Purpose: backlight driver for WM831x PMIC current-sink hardware, including DCDC4 sequencing and current-level selection. `wm831x_backlight_set()` handles power-up/power-down transitions, programs `WM831X_CS1_ISEL_MASK`, and keeps a cached `current_brightness`.

Important symbols/config: `struct wm831x_backlight_data`, `wm831x_backlight_set()`, and platform data fields `max_uA` and `isink`. Probe converts `max_uA` into the maximum supported sink index using `wm831x_isinkv_values[]`, selects current sink 1 or 2, configures the DC4 feedback source, and registers a raw backlight.

Dependencies/integration role: depends on WM831x core/pdata/regulator headers and platform data from the parent device. Integration is fully platform-data based; there is no OF parsing in this file.

Risks/study notes: because it is hard platform-data driven, bad parent data fails early. Error handling during a power transition explicitly forces both DCDC and ISINK back off, which is safety-conscious but means failed updates can cause abrupt blackouts. Probe disables DCDC before first status update to ensure a known bootstrap sequence.

## `sources/bpf-next/drivers/video/cmdline.c`
Purpose: common parser/storage for `video=` kernel command-line options used by fbdev/DRM-style display drivers. It records either named options (`video=<name>:...`) or a global option string, and exposes lookup helpers.

Important symbols/config: `video_options[FB_MAX]`, `video_option`, `video_of_only`, `video_get_options()`, `__video_get_options()`, and `video_setup()` registered via `__setup("video=", ...)`. `video_of_only` gates non-OF consumers when `video=ofonly` is present.

Dependencies/integration role: depends only on boot command-line setup infrastructure and the public `video/cmdline.h` API. Drivers call the exported helpers later; this file does not interpret option contents beyond storing strings and matching prefixes.

Risks/study notes: named options are limited to `FB_MAX` entries and additional ones are silently dropped once the array is full. Lookup returns the last matching named option seen, otherwise the global option. There is intentionally very little syntax validation here.

## `sources/bpf-next/drivers/video/console/Kconfig`
Purpose: Kconfig menu for console display backends under `drivers/video/console`. It controls whether VGA, MDA, Newport, STI, dummy console, and framebuffer console support are built, plus several framebuffer-console behaviors.

Important symbols/config: `VGA_CONSOLE`, `MDA_CONSOLE`, `DUMMY_CONSOLE`, `FRAMEBUFFER_CONSOLE`, `FRAMEBUFFER_CONSOLE_LEGACY_ACCELERATION`, `FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER`, `FRAMEBUFFER_CONSOLE_ROTATION`, and `STI_CONSOLE`. The file also defines dummy-console geometry defaults via `CONFIG_DUMMY_CONSOLE_COLUMNS/ROWS`.

Dependencies/integration role: encodes arch dependencies and selects helper subsystems like `FONT_SUPPORT`, `CRC32`, `VT_HW_CONSOLE_BINDING`, and `APERTURE_HELPERS`. These symbols directly drive object selection in the local Makefile and change runtime console takeover behavior.

Risks/study notes: deferred takeover only exists for built-in fbdev (`FB=y`) plus dummy console, so it is a compile-time policy choice, not just a runtime switch. `FRAMEBUFFER_CONSOLE_DETECT_PRIMARY` and rotation are opt-in and can materially change which device gets console ownership.

## `sources/bpf-next/drivers/video/console/Makefile`
Purpose: build map for console backend objects. It conditionally includes `dummycon.o`, `newport_con.o`, `sticon.o`, `vgacon.o`, and `mdacon.o` based on the matching Kconfig symbols.

Important symbols/config: `obj-$(CONFIG_DUMMY_CONSOLE)`, `obj-$(CONFIG_SGI_NEWPORT_CONSOLE)`, `obj-$(CONFIG_STI_CONSOLE)`, `obj-$(CONFIG_VGA_CONSOLE)`, and `obj-$(CONFIG_MDA_CONSOLE)`. There is no composite library or ordering logic here.

Dependencies/integration role: this file is the compile-time bridge from `drivers/video/console/Kconfig` to actual object inclusion. Runtime console selection and takeover are entirely implemented in the source files.

Risks/study notes: none algorithmic here; this is purely build plumbing. For research, use it to confirm which console backends exist in this subtree and how they enter the kernel image/module set.

## `sources/bpf-next/drivers/video/console/dummycon.c`
Purpose: minimal fallback `consw` implementation used when no real low-level console is active, and as the starting console before fbcon takeover. Most operations are intentionally no-ops.

Important symbols/config: `DUMMY_COLUMNS`, `DUMMY_ROWS`, `dummy_con`, and the deferred-takeover notifier machinery behind `CONFIG_FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER`. `dummycon_putc()` / `putcs()` notify registered listeners when the first non-erase output occurs.

Dependencies/integration role: depends on console/vt core and optionally on the deferred fbcon takeover path. It exports `dummy_con` so generic console code can fall back to it.

Risks/study notes: this driver does not render anything; it just tracks geometry and, optionally, output activity. Deferred takeover correctness depends on `console_lock` discipline, and erase-only writes are intentionally ignored to avoid spurious handoff.

## `sources/bpf-next/drivers/video/console/mdacon.c`
Purpose: direct hardware text console for MDA/Hercules adapters, including card detection, register programming, cursor management, scrolling, and attribute conversion. It owns a configurable virtual-console range and writes directly to mapped monochrome video RAM.

Important symbols/config: the MDA register helpers (`write_mda_b/w()`), detection/init paths (`mda_detect()`, `mda_initialize()`), attribute helpers (`mda_convert_attr()`, `mdacon_build_attr()`), and `mda_con`. Boot/module configuration comes from `mdacon=` and module params `mda_first_vc` / `mda_last_vc`.

Dependencies/integration role: depends on x86 VGA I/O helpers, VT buffer helpers, direct memory-mapped screen access, and `do_take_over_console()`. It installs itself over a VC slice rather than all consoles by default.

Risks/study notes: probing is invasive by modern standards: it writes test patterns into VRAM and busy-waits on status bits to distinguish card types. Geometry, scanline, and cursor behavior are hardcoded for legacy text hardware, so this code is mostly relevant for ABI/history and low-level console behavior.

## `sources/bpf-next/drivers/video/console/newport_con.c`
Purpose: SGI Newport console driver that renders text directly through Newport graphics hardware rather than a character-mode framebuffer. It manages MMIO drawing, palette init, cursor state, logo display, font uploads, and console scrolling.

Important symbols/config: global `npregs`, the `RENDER()` macro, `newport_reset()`, `newport_get_screensize()`, `newport_show_logo()`, per-console `font_data[]`, and `newport_con`. Probe is GIO-bus based, maps one Newport MMIO region, and takes over all consoles.

Dependencies/integration role: depends on Newport register definitions, GIO bus APIs, Linux logo/font helpers, and VT console interfaces. It is effectively a singleton device driver: if one console is already active, a second Newport is rejected with `-EBUSY`.

Risks/study notes: this file has extensive global mutable state and hand-coded MMIO sequencing, so races or ordering bugs are difficult to reason about. Scroll logic mixes hardware top-scan tricks with software redraw paths. Font lifetime is reference-counted manually across VCs, which is important if studying console font ABI.

## `sources/bpf-next/drivers/video/console/sticon.c`
Purpose: HP STI firmware-backed text console that delegates character drawing, clears, and block moves to STI ROM/firmware calls. It also supports runtime font replacement per VC.

Important symbols/config: global `sticon_sti`, `font_data[MAX_NR_CONSOLES]`, `sticon_putcs()`, `sticon_scroll()`, `sticon_set_font()`, `sticon_blank()`, and the exported `sti_con` console switch. `sticonsole_init()` fetches the first STI ROM with `sti_get_rom(0)` and takes over all consoles.

Dependencies/integration role: depends on the STI core API, VT/font helpers, CRC32, and fb headers. Font uploads allocate a synthetic `sti_rom_font`, convert it with `sti_font_convert_bytemode()`, deduplicate by CRC, and resize the VC to match the new font metrics.

Risks/study notes: firmware is the real rendering engine, so behavior/debuggability depends heavily on the STI implementation. The font path is nontrivial and globally shared; bugs there can affect all text consoles using the same cooked font object. The `vga_is_gfx`/blanking gating is also global rather than per-device.

## `sources/bpf-next/drivers/video/console/vgacon.c`
Purpose: classic VGA/EGA/CGA/MDA text console backend, handling startup detection, cursor control, palette programming, blanking, hard scrollback/origin tricks, font upload, and console resize. It is the default low-level console when a VGA-like boot screen is registered.

Important symbols/config: the many `vga_*` globals describing hardware state, `vgacon_startup()`, `vgacon_init()`, `vgacon_cursor()`, `vgacon_scroll()`, `vgacon_do_font_op()`, `vgacon_adjust_height()`, and exported `vga_con`. `vgacon_register_screen()` sets `conswitchp` and seeds the boot `screen_info` source.

Dependencies/integration role: depends on raw VGA I/O, `screen_info`, VT/unimap helpers, and the generic console core. It can fall back to `dummy_con` when no usable VGA text environment exists, and it exports operations used by other kernel subsystems.

Risks/study notes: this is dense stateful low-level code with many global flags (`vga_is_gfx`, `vga_vesa_blanked`, `vga_512_chars`, hardscroll state). Font loading directly reprograms sequencer/graphics controller registers and may change console geometry. Scroll/origin handling only works in text mode and interacts subtly with wraparound VRAM use.

## `sources/bpf-next/drivers/video/display_timing.c`
Purpose: shared cleanup helper for dynamically allocated `struct display_timings`. `display_timings_release()` deep-frees each owned timing entry, then the `timings` array, then the container.

Important symbols/config: only `display_timings_release()` is defined and exported with `EXPORT_SYMBOL_GPL`. There is no allocation logic here.

Dependencies/integration role: depends on `kfree()` and the `video/display_timing.h` data structure contract. Other display-timing parsers/builders are expected to call this when they own heap-allocated timing entries.

Risks/study notes: ownership is deep and exclusive; callers must not pass statically allocated or shared timing entries into this release path. This file is tiny but ABI-relevant because it defines the expected lifetime model for `display_timings`.

## `sources/bpf-next/drivers/video/fbdev/68328fb.c`
Purpose: fbdev driver for the MC68x328 LCD controller that assumes hardware is already configured by board code/firmware and mainly exposes the framebuffer memory through the fbdev API. It uses a static `struct fb_info` and derives defaults from controller registers like `LXMAX`, `LYMAX`, `LPICF`, and `LSSA`.

Important symbols/config: `mc68x328fb_check_var()`, `mc68x328fb_set_par()`, `mc68x328fb_setcolreg()`, `mc68x328fb_pan_display()`, `mc68x328fb_mmap()`, and the `mc68x328fb_ops` table. `get_line_length()` defines stride rounding, and the default mode/fix structs seed the fbdev-visible configuration.

Dependencies/integration role: depends on architecture-specific MC68x328 register headers plus classic fbdev helpers. Init allocates a cmap, registers the framebuffer, and reports geometry and base address; module cleanup only unregisters/deallocates resources.

Risks/study notes: `mc68x328fb_setup()` ignores options, `set_par()` only updates `line_length` and does not program hardware, and MMU builds return `-EINVAL` for `mmap()`. The comments explicitly say color/cmap support is minimal and board-specific controller setup is out of scope, so this driver is mostly a thin fbdev wrapper over preinitialized hardware.
