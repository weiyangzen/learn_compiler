## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pro5.c`
Purpose: SoC-specific UniPhier PRO5 pinctrl description and platform-driver glue. The file is almost entirely declarative: pin metadata, mux groups, function-to-group mappings, GPIO mux behavior, and `of_match`/probe wiring.

Important symbols/configuration: `uniphier_pro5_pins[]` defines 256 pins with packed IE/drive/pull attributes via `UNIPHIER_PINCTRL_PIN`. Peripheral groups such as `emmc`, `i2c*`, `nand`, `pcie`, `sd`, `spi*`, `system_bus*`, `uart*`, `usb*`, and `gpio_range` map pins to mux values. `uniphier_pro5_get_gpio_muxval()` returns GPIO mux `14` for XIRQ GPIO offsets 120..141 and `15` otherwise. `uniphier_pro5_pindata` sets `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE`.

Dependencies/integration: Depends on the generic UniPhier core in `pinctrl-uniphier.h` and the unseen `uniphier_pinctrl_probe()` / PM ops implementation. Integrated through DT compatible `socionext,uniphier-pro5-pinctrl` and `builtin_platform_driver`.

Risks/study notes: Large table-driven file, so correctness is dominated by table accuracy. Several pins use fixed drive settings or `-1` control indices, meaning the core must treat them as non-programmable. `gpio_range_pins[]` is a nontrivial logical GPIO ordering layer worth checking against hardware docs when debugging GPIO numbering or XIRQ aliasing.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pxs2.c`
Purpose: PXS2 SoC pinctrl database plus probe/DT registration. It enumerates pins and the mux topology for audio, storage, Ethernet, serial, USB, and GPIO exposure.

Important symbols/configuration: `uniphier_pxs2_pins[]` mixes programmable and fixed-drive/fixed-input pins. Functional groups cover audio input/output paths (`ain*`, `aout*`, IEC variants), `emmc`, three Ethernet modes (`ether_mii`, `ether_rgmii`, `ether_rmii`), `i2c*`, `nand`, `sd`, `spi*`, `system_bus`, `uart*`, `usb*`, and two GPIO ranges. `uniphier_pxs2_get_gpio_muxval()` returns `14` for GPIO offsets 120..143 (commented as XIRQ aliases) and `15` otherwise. `caps = 0`.

Dependencies/integration: Same UniPhier core dependency pattern as other SoC files. Registered for `socionext,uniphier-pxs2-pinctrl` using `builtin_platform_driver`.

Risks/study notes: Many alternate functions reuse the same pins with different mux values, especially audio, UART, and USB-device IRQ pins, so DT conflicts are easy to create. The GPIO/XIRQ alias comment is important: GPIO numbering is not a direct pin-number mirror. No special capability flags means this SoC uses baseline core behavior.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-pxs3.c`
Purpose: PXS3 SoC pinctrl description with richer per-pin capabilities than earlier UniPhier variants. It defines muxing, drive/pull metadata, GPIO exposure, and driver registration.

Important symbols/configuration: `uniphier_pxs3_pins[]` uses `UNIPHIER_PIN_IECTRL_EXIST` heavily and 3-bit drive control on many pins. Groups include audio (`ain*`, `aout*`, IEC), storage (`emmc`, `nand`, `sd`), dual Ethernet instances (`ether_*`, `ether1_*`), `i2c*`, `spi*`, `system_bus`, `uart*`, and `usb*`. `uniphier_pxs3_get_gpio_muxval()` has special XIRQ handling: offsets 120..143 return mux `0` if the physical pin is 219..234, else `14`; non-XIRQ GPIOs use `15`. `uniphier_pxs3_pindata.caps = UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.

Dependencies/integration: Hooks into the common UniPhier pinctrl core; matched by `socionext,uniphier-pxs3-pinctrl`.

Risks/study notes: There is an apparent typo in `ain2_groups[]`: it lists `"ain1_dat4"` instead of `"ain2_dat4"`, which would misadvertise available groups for the `ain2` function. The per-pin input-enable capability means PXS3 behavior may differ from other UniPhier SoCs during pinconf operations. The GPIO mux logic suggests XIRQ lines exist both as native IRQ pads and as aliased GPIO-space objects.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-sld8.c`
Purpose: SLD8 SoC-specific pinctrl tables and registration code. Compared with newer UniPhier files, it includes dedicated system-bus pins alongside multiplexed pins.

Important symbols/configuration: `uniphier_sld8_pins[]` defines a mixed namespace: multiplexed PCA/NAND/SD/USB/etc. pins, then “dedicated pins” 136..150 for system bus signals using mux value `-1`. Groups/functions cover `emmc`, Ethernet MII/RMII, `i2c*`, `nand`, `sd`, `spi0`, `system_bus` plus CS lines, `uart*`, `usb*`, and three GPIO ranges. `uniphier_sld8_get_gpio_muxval()` uses a `switch` with special cases for XIRQ offset windows: 120..127 -> `0`, 128..132 and 134..135 -> `14`, default `15`. `caps = 0`.

Dependencies/integration: Standard UniPhier probe path; DT compatible is `socionext,uniphier-sld8-pinctrl`.

Risks/study notes: Dedicated system-bus pins with `-1` mux values rely on the core tolerating “no mux programming” semantics. The GPIO ranges are sparse and reordered; GPIO offset to pin mapping is not intuitive. XIRQ13 is absent from the special-case switch, matching the gap in `gpio_range2_pins[]`, so edge-case IRQ numbering deserves care.

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier.h`
Purpose: Shared UniPhier pinctrl ABI for SoC description files. It defines the packed pin-attribute encoding, group/function descriptor types, helper macros, and core probe/PM declarations.

Important symbols/configuration: Bitfield layout macros split packed `drv_data` into input-enable, drive-control register index, drive type, pull-control register index, and pull direction. Enums `uniphier_pin_drv_type` and `uniphier_pin_pull_dir` define hardware policy values. Accessors like `uniphier_pin_get_drv_type()` unpack `drv_data`. Macros `UNIPHIER_PINCTRL_PIN`, `UNIPHIER_PINCTRL_GROUP`, `UNIPHIER_PINCTRL_GROUP_GPIO`, and `UNIPHIER_PINMUX_FUNCTION` generate descriptor initializers with a compile-time size check. Capability flags are `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE` and `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`.

Dependencies/integration: Used by all UniPhier SoC data files and by the unseen generic UniPhier driver implementation. Depends on Linux pinctrl types and generic kernel bit helpers.

Risks/study notes: The packed attribute scheme stores an integer bitfield in `void *drv_data`; this is common in kernel pinctrl code but requires consistent word size assumptions and careful masking. `BUILD_BUG_ON_ZERO` in `UNIPHIER_PINCTRL_GROUP` catches pin/mux array length drift at compile time, which is critical for these table-heavy drivers.

## `sources/bpf-next/drivers/pinctrl/visconti/Kconfig`
Purpose: Kconfig entrypoints for Toshiba Visconti pinctrl support.

Important symbols/configuration: `PINCTRL_VISCONTI` is an internal bool selecting `PINMUX`, `GENERIC_PINCONF`, `GENERIC_PINCTRL_GROUPS`, and `GENERIC_PINMUX_FUNCTIONS`. `PINCTRL_TMPV7700` is the user-visible driver option gated by `OF` and `ARCH_VISCONTI || COMPILE_TEST`, defaulting on `ARCH_VISCONTI`.

Dependencies/integration: Enables the common Visconti core and TMPV7700 SoC frontend. This is the build-time switch that feeds the matching `Makefile`.

Risks/study notes: Only TMPV7700 is modeled here. The separation between `PINCTRL_VISCONTI` and `PINCTRL_TMPV7700` means common code can be built only when at least one SoC selects it.

## `sources/bpf-next/drivers/pinctrl/visconti/Makefile`
Purpose: Build rules for Visconti pinctrl objects.

Important symbols/configuration: `pinctrl-common.o` is built with `CONFIG_PINCTRL_VISCONTI`; `pinctrl-tmpv7700.o` is built with `CONFIG_PINCTRL_TMPV7700`.

Dependencies/integration: Mirrors the Kconfig layering: common core plus one SoC-specific frontend.

Risks/study notes: Straightforward. Any new Visconti SoC would need both a Kconfig symbol and a Makefile entry.

## `sources/bpf-next/drivers/pinctrl/visconti/pinctrl-common.c`
Purpose: Shared runtime implementation for Visconti pinctrl/pinmux/pinconf drivers. This file contains the actual register programming logic; SoC files only provide metadata.

Important symbols/configuration: `struct visconti_pinctrl` stores MMIO base, pinctrl descriptors, SoC devdata, and a spinlock. `visconti_pin_config_set()` handles generic pinconf writes for bias and drive strength; pull-up/down is implemented via `pudsel` and `pude`, while drive strength accepts only 2/4/8/16/24/32 mA and encodes them into a 4-bit field using `DIV_ROUND_CLOSEST(arg, 2) - 1`. `visconti_set_mux()` writes the group’s mux register/mask/value. `visconti_gpio_request_enable()` switches a pin back to its GPIO mux definition. `visconti_pinctrl_probe()` allocates runtime pin descriptors, maps MMIO, registers pinctrl, optionally calls a SoC unlock hook, and enables the controller.

Dependencies/integration: Relies on SoC metadata from `pinctrl-common.h`, generic pinctrl core helpers, Linux IO helpers, and `devm_pinctrl_register_and_init()`. Used by `pinctrl-tmpv7700.c`.

Risks/study notes: There is no readback/verification after writes. Unsupported drive-strength values fail with `-EINVAL`; unsupported pinconf params fail with `-EOPNOTSUPP`. The GPIO request path indexes `devdata->gpio_mux[pin]` directly, so SoC tables must cover every pin. Locking is register-wide via one spinlock, which is simple but coarse.

## `sources/bpf-next/drivers/pinctrl/visconti/pinctrl-common.h`
Purpose: Shared Visconti description header for SoC data files and the common implementation.

Important symbols/configuration: Defines macros for pin arrays (`VISCONTI_PINS`), pin descriptors (`VISCONTI_PIN`), group-name arrays (`VISCONTI_GROUPS`), group descriptors (`VISCONTI_PIN_GROUP`), and function descriptors (`VISCONTI_PIN_FUNCTION`). Core structs are `visconti_desc_pin`, `visconti_mux`, `visconti_pin_group`, `visconti_pin_function`, and `visconti_pinctrl_devdata`.

Dependencies/integration: Acts as the contract between declarative SoC files and `visconti_pinctrl_probe()`.

Risks/study notes: Group names are suffixed with `"_grp"` by macro, so function group-name arrays must use those exact strings. `gpio_mux` is a per-pin array rather than a per-group mapping, matching the common GPIO enable path.

## `sources/bpf-next/drivers/pinctrl/visconti/pinctrl-tmpv7700.c`
Purpose: TMPV7700-specific Visconti pinctrl frontend. It defines pins, mux groups/functions, GPIO mux fallback data, an MMIO unlock sequence, and a probe wrapper.

Important symbols/configuration: Register offsets `REG_PINMUX1..5`, drive/pull control registers, and unlock registers/key are defined locally. `pins_tmpv7700[]` describes 35 pins with register offsets/shifts for drive and pull. `groups_tmpv7700[]` encodes mux masks and values for I2C, SPI, UART, PWM, and PCM interfaces. `functions_tmpv7700[]` exposes those groups as mux functions. `gpio_mux_tmpv7700[]` defines the “GPIO mode” register mask for pins 0..31; `.val = 0` means GPIO is selected by clearing the relevant mux bits. `tmpv7700_pinctrl_unlock()` writes a magic number before pinctrl use. DT compatible is `toshiba,tmpv7708-pinctrl`.

Dependencies/integration: Uses the generic Visconti runtime via `visconti_pinctrl_probe()`. Registration is via `arch_initcall()` and `platform_driver_register()`, not `builtin_platform_driver`.

Risks/study notes: `gpio_mux_tmpv7700[]` only contains 32 entries, while `pins_tmpv7700[]` has 35 pins; if pins 32..34 are ever requested as GPIOs, the common `gpio_mux[pin]` indexing would go out of bounds. The DT compatible says `tmpv7708`, while the driver/Kconfig say `tmpv7700`; that may be intentional family naming, but it is worth verifying against bindings.

## `sources/bpf-next/drivers/pinctrl/vt8500/Kconfig`
Purpose: Kconfig menu for VIA/Wondermedia WMT-family pinctrl drivers.

Important symbols/configuration: Internal `PINCTRL_WMT` selects `PINMUX` and `GENERIC_PINCONF`. SoC-specific bools are `PINCTRL_VT8500`, `PINCTRL_WM8505`, `PINCTRL_WM8650`, `PINCTRL_WM8750`, and `PINCTRL_WM8850`, all gated under `if ARCH_VT8500` and selecting `PINCTRL_WMT`. Architecture dependencies vary per SoC.

Dependencies/integration: Controls building of shared WMT code and each data-only SoC frontend.

Risks/study notes: These options are architecture-specific rather than `COMPILE_TEST`-friendly, so build coverage is narrower than in the Visconti case.

## `sources/bpf-next/drivers/pinctrl/vt8500/Makefile`
Purpose: Build rules for WMT/VT8500-family pinctrl objects.

Important symbols/configuration: `pinctrl-wmt.o` is the shared implementation behind `CONFIG_PINCTRL_WMT`; each SoC file is gated by its corresponding config symbol.

Dependencies/integration: Mirrors Kconfig and the data-only frontend design used by these drivers.

Risks/study notes: No surprises; the important architectural split is shared core vs. SoC tables.

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-vt8500.c`
Purpose: VT8500 SoC pinctrl frontend. It provides bank register layout, pin numbering, pin names, a parallel group-name list, and probe/DT registration.

Important symbols/configuration: `vt8500_banks[]` defines seven GPIO banks using `WMT_PINCTRL_BANK`; comments warn bank order controls exported pin numbering. `WMT_PIN(...)` macros encode bank/bit into pin IDs. `vt8500_pins[]` gives human-readable pin descriptors for UART/SPI/SD/MMC/MS/I2C/MII/IDE/video/LCD and external GPIO pins. `vt8500_groups[]` is a flat string array that must match `vt8500_pins[]` order exactly. `vt8500_pinctrl_probe()` packages these arrays into `struct wmt_pinctrl_data` and calls `wmt_pinctrl_probe()`.

Dependencies/integration: Depends on unseen `pinctrl-wmt.h` and `wmt_pinctrl_probe()`. Bound through `via,vt8500-pinctrl` and `builtin_platform_driver`.

Risks/study notes: This is purely data plumbing; the key maintenance hazard is ordering drift between macro-defined pin IDs, `vt8500_pins[]`, and `vt8500_groups[]`. Since group names are one-per-pin, the shared WMT core likely treats each pin as an individual selectable group.

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8505.c`
Purpose: WM8505 SoC pinctrl frontend using the WMT shared core.

Important symbols/configuration: `wm8505_banks[]` describes eleven banks, including bank 10 at offsets `0x500..0x50c`, unlike VT8500. Pin IDs cover external GPIO/wakeup, SD/MMC, video in/out, NOR address/data buses, AC97, serial flash, SPI, UART, and I2C. `wm8505_pins[]` provides descriptors; `wm8505_groups[]` is the same-order name list. Probe allocates `wmt_pinctrl_data` and forwards to `wmt_pinctrl_probe()`.

Dependencies/integration: Bound via `wm,wm8505-pinctrl`; relies entirely on the shared WMT implementation for behavior.

Risks/study notes: As with VT8500, bank ordering and group-name ordering are structural contracts. The NOR/VDOUT-sized pin ranges are large, so off-by-one mistakes would be costly but are not apparent in this excerpt.

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8650.c`
Purpose: WM8650 WMT-family pinctrl description.

Important symbols/configuration: `wm8650_banks[]` includes register sets for data, direction, and additional control offsets (`0x480..0x4dc`). Pin inventory covers external GPIO/wakeup/suspend, SD0/SD1, video I/O, I2C, SPI0, UART0-3, and keypad rows/columns. `wm8650_pins[]` and `wm8650_groups[]` again form a strict parallel mapping. Probe simply fills `wmt_pinctrl_data`.

Dependencies/integration: DT compatible `wm,wm8650-pinctrl`; runtime logic delegated to shared WMT code.

Risks/study notes: Data-only file with the same ordering sensitivity as siblings. SD1 is split across bank 3 and bank 7 definitions, so tracing SD1 mux/debug issues will require careful attention to non-contiguous pin numbering.

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8750.c`
Purpose: WM8750 SoC pinctrl data for the WMT core.

Important symbols/configuration: `wm8750_banks[]` extends to eleven banks. Pins cover external GPIO/wakeup, video I/O, SPI0 with multiple chip selects (`spi0_ss`, `spi0_ssb`, `spi0_ss2`, `spi0_ss3`), SD0/SD1/SD2, I2C0-2, UART0-3, and PWM outputs. `wm8750_pins[]` and `wm8750_groups[]` are parallel arrays. Probe is the standard WMT wrapper.

Dependencies/integration: Registered for `wm,wm8750-pinctrl`; depends on `wmt_pinctrl_probe()`.

Risks/study notes: The presence of many SD ports and multiple SPI chip-select variants increases the chance of mux conflicts elsewhere in the unseen core or DT usage. This file itself is static metadata.

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wm8850.c`
Purpose: WM8850 SoC pinctrl frontend for the WMT common layer.

Important symbols/configuration: `wm8850_banks[]` resembles WM8750. Pin set covers external GPIO, more wakeup/suspend lines than WM8750, video I/O, SPI0, SD0/SD1/SD2, I2C0-2, UART0-2, and PWM outputs. `wm8850_pins[]`/`wm8850_groups[]` retain the one-pin/one-group parallel layout. Probe constructs `wmt_pinctrl_data` and calls the shared probe.

Dependencies/integration: Bound by `wm,wm8850-pinctrl`; behavior lives in the unseen WMT core.

Risks/study notes: Compared with WM8750, UART3 is absent, so downstream users cannot assume feature parity across WMT SoCs. The file remains table-centric; maintenance risk is mostly misordered or misnamed entries rather than algorithmic bugs.
