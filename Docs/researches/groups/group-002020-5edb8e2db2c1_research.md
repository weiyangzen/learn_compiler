## `sources/bpf-next/drivers/input/keyboard/pxa27x_keypad.c`
Platform input driver for the Marvell/PXA27x keypad block, covering matrix keys, direct keys, and up to two rotary encoders. Key logic is split across property parsing (`marvell,*`, `matrix_keypad_*` helpers), scan/report paths for `KPAS`/`KPDK`/`KPREC`, and open/close plus sleep PM that gate the keypad clock and wake IRQ. Integration is as `pxa27x-keypad` with OF match `marvell,pxa27x-keypad`; visible risk is a likely rotary bug in `pxa27x_keypad_scan_rotary()` where the loop always calls `report_rotary_event(keypad, 0, ...)`, so encoder 1 appears to be reported through slot 0.

## `sources/bpf-next/drivers/input/keyboard/qt1050.c`
I2C/regmap driver for the Microchip AT42QT1050 5-key capacitive controller. It uses regmap access tables and per-child firmware nodes (`reg`, `linux,code`, optional `microchip,*` tuning) to program thresholds, averaging, and charge delay, then decodes a non-contiguous key-status bit layout in a threaded IRQ. Integration is through OF `microchip,qt1050`, EV_KEY input reporting, and PM writes to `QT1050_LPMODE`; study notes include the dead `button.num < 0` check on a `u32` and reliance on zero-initialized `ts->keys[]`/`KEY_RESERVED` for unspecified channels.

## `sources/bpf-next/drivers/input/keyboard/qt1070.c`
Simpler SMBus driver for the Atmel AT42QT1070 with a fixed 7-key mapping (`KEY_0`..`KEY_6`). Probe identifies the chip, calibrates, resets, registers an input device, and a threaded IRQ acks `DET_STATUS` then diffs `KEY_STATUS` against `last_keys`. Integration is via I2C id / OF `qt1070` and wake handling is just `enable_irq_wake()`/`disable_irq_wake()`. Main limitation is that the keymap is hard-coded and there is little configuration or error recovery beyond basic register I/O checks.

## `sources/bpf-next/drivers/input/keyboard/qt2160.c`
AT42QT2160 touch-keyboard driver with optional LED-class support. It reads a 16-key matrix from contiguous status bytes (`GSTAT` through `GPIOS`), supports either IRQ-driven input or polled input when no IRQ exists, and optionally exposes 8 LED outputs via `CONFIG_LEDS_CLASS`. Integration depends on I2C SMBus plus optional LED framework; notable caveats are that PWM duty is global to all LEDs and several I/O helper paths ignore write/read failures after logging.

## `sources/bpf-next/drivers/input/keyboard/samsung-keypad.c`
Samsung matrix keypad platform driver with DT parsing, runtime PM, and explicit row/column scanning by driving `KEYIFCOL` and sampling `KEYIFROW`. Important structure is `samsung_chip_info` for SoC-specific `column_shift`, `samsung_keypad_parse_dt()` for keymap construction, and start/stop/suspend paths that coordinate clocking, IRQ masking, and wakeup enable. Integration is through OF compatibles `samsung,s3c6410-keypad` / `samsung,s5pv210-keypad` or platform ids; risks are the fairly intricate IRQ/poll-stop synchronization and the unusual manual `devm_kfree()` cleanup of DT-derived platform data at the end of probe.

## `sources/bpf-next/drivers/input/keyboard/sh_keysc.c`
SuperH KEYSC keypad driver built around a threaded ISR that repeatedly drives KEYOUT lines, reads KEYIN lines, and merges samples with bitmap logic (`keys0`/`keys1`) before reporting changes. Hardware mode is selected from `sh_keysc_mode[]`, while platform data (`sh_keysc_info`) supplies keycodes, timing, and mode. Integration is legacy platform-data only with manual resource management, pm_runtime, and wake support; study notes are that the ISR is dense and heavily bit-oriented, so mode/keyout/keyin mismatches would be hard to diagnose.

## `sources/bpf-next/drivers/input/keyboard/snvs_pwrkey.c`
i.MX SNVS ON/OFF power-key driver using a syscon regmap. The IRQ handles `SNVS_LPSR_SPO`, old silicon (`minor_rev == 0`) synthesizes press+release immediately, and newer silicon arms a timer that polls `SNVS_HPSR_BTN` to emit stable press/release transitions. Integration is OF-only (`fsl,sec-v4.0-pwrkey`) with optional `linux,keycode`, `power-off-time-sec`, and wake IRQ setup; main caveat is that observable behavior depends on silicon revision and timer-driven follow-up rather than a single interrupt state read.

## `sources/bpf-next/drivers/input/keyboard/spear-keyboard.c`
SPEAr internal keyboard controller driver with fixed 16x16 scan-code space and single-event register reads from `DATA_REG`. `st,mode` is required, open programs the controller based on the keypad clock rate, the IRQ reports a press and auto-releases the previous `last_key`, and PM can reprogram clock-derived timing for suspend wake. Integration is a platform driver using `matrix_keypad_build_keymap()` and `BUS_HOST`; visible design bias is toward one active key at a time rather than full matrix state tracking.

## `sources/bpf-next/drivers/input/keyboard/st-keyscan.c`
STMicroelectronics keyscan driver for hardware that exposes the whole matrix as a 16-bit state register. DT supplies rows, columns, and optional `st,debounce-us`; open/start programs debounce and dimensions, and the IRQ XORs `last_state` against the current `KEYSCAN_MATRIX_STATE` to report changes through the auto-built keymap. Integration is OF-only (`st,sti-keyscan`) with sleep wake capability; hard limit is `ST_KEYSCAN_MAXKEYS == 16`, so larger matrices are out of scope in this implementation.

## `sources/bpf-next/drivers/input/keyboard/stmpe-keypad.c`
Keypad child driver for STMPE MFD parts, parameterized by `stmpe_keypad_variant` to describe FIFO width, row/column GPIO capabilities, auto-increment, and pull-up requirements. It parses matrix-keypad properties, derives which row/col pins are actually used from non-`KEY_RESERVED` keymap entries, programs alt-functions and scan/debounce registers, and drains FIFO bytes into MSC_SCAN + EV_KEY reports. Integration depends on parent STMPE services (`stmpe_enable`, `stmpe_set_altfunc`, block/reg reads); the key thing to study is variant-dependent GPIO mapping and the fact that only normal key FIFO bytes are decoded here.

## `sources/bpf-next/drivers/input/keyboard/stowaway.c`
Very small serio driver for the Stowaway RS232 keyboard. It is essentially a static 128-entry scancode table, an interrupt callback that reports press/release when the table entry is nonzero, and connect/disconnect glue around `serio_open()` and input registration. Integration is through `SERIO_RS232` + `SERIO_STOWAWAY`; the visible protocol layer is minimal and silently ignores unmapped codes.

## `sources/bpf-next/drivers/input/keyboard/sun4i-lradc-keys.c`
Allwinner LRADC-based analog key driver for resistor-ladder tablet buttons on channel 0. DT child nodes define `(channel, voltage, linux,code)` tuples, the IRQ converts raw 6-bit LRADC data into a voltage using a variant-specific Vref divisor, picks the closest configured voltage, caches the active keycode, and reports release on key-up IRQ. Integration is via OF compatibles for A10/A83T/R329, optional clock/reset handling, regulator-backed Vref, and optional wake IRQ; the important operational risk is that mapping is nearest-value, so resistor tolerances and supply variation directly affect key decoding.

## `sources/bpf-next/drivers/input/keyboard/sunkbd.c`
Sun serial keyboard driver with explicit protocol handling for reset, layout query, LED control, key click, and bell state. The interrupt path doubles as a protocol state machine (`reset`, `layout`) and key event source, while `sunkbd_reinit()` restores LEDs/beeps after keyboard reset using a workqueue and wait queue. Integration is through serio matching both explicit Sun protocol and `SERIO_UNKNOWN` probe mode; study notes are that state is timing-sensitive and the driver carefully pauses RX when toggling `enabled`.

## `sources/bpf-next/drivers/input/keyboard/tc3589x-keypad.c`
TC35893 keypad child driver layered on the TC3589x MFD. It validates row/col counts, programs keypad size, debounce/settle, GPIO pull-ups, and FIFO IRQ masks, then decodes FIFO event bytes into matrix scan codes using `MATRIX_SCAN_CODE()`. Integration is OF-based (`keypad,num-columns`, `keypad,num-rows`, `linux,keymap`, optional debounce/no-autorepeat/wakeup) and depends on `tc3589x_reg_*` / `tc3589x_set_bits`; suspend/resume behavior is subtle because `keypad_stopped` also gates whether wakeup handling toggles IRQ wake versus re-enabling hardware.

## `sources/bpf-next/drivers/input/keyboard/tca8418_keypad.c`
Driver for the TI TCA8418 I2C keypad expander. It configures row/column pins into keypad mode, enables column debouncing, services the chip FIFO in a threaded IRQ, converts 1-based event codes into `(row,col)` coordinates, and uses the matrix-keymap helper for keycode expansion. Integration is via I2C / OF `ti,tca8418`; study notes are the overflow warning-only behavior and the custom row/column decode math around `TCA8418_MAX_COLS`.

## `sources/bpf-next/drivers/input/keyboard/tegra-kbc.c`
Full-featured Tegra matrix keyboard controller driver with programmable pin mux, FIFO event parsing, optional ghost filtering, timer-based continuous polling after a keypress interrupt, and special suspend/wakeup handling. The main flow is DT parsing of row/col pin lists, hardware init in `tegra_kbc_start()`, FIFO-to-key translation in `tegra_kbc_report_keys()`, and suspend logic that switches from FIFO interrupts to keypress wake interrupts. Integration is OF-only for Tegra20/30/114 and depends on matrix-keymap, clock, and reset frameworks; visible study note is that fields such as `keymap_data`, `use_fn_map`, and `wakeup_key` are declared but not populated in this snippet, so those branches appear inactive here.

## `sources/bpf-next/drivers/input/keyboard/tm2-touchkey.c`
Samsung/Cypress touchkey driver for several close variants, combining I2C key events, regulator-managed power, and an LED class device for backlight control. Variant descriptors control register layout and whether LED commands are sent with or without an address register; DT may provide `linux,keycodes`, otherwise it defaults to two keys. Integration is via I2C with OF compatibles for tm2/midas/aries/tc360; notable caveat is that `TM2_TOUCHKEY_BIT_PRESS_EV` leads to reporting releases, so the protocol’s bit naming is counterintuitive in the visible code.

## `sources/bpf-next/drivers/input/keyboard/twl4030_keypad.c`
TWL4030 family matrix keypad driver using the TWL I2C accessor layer and controller-side key decoding. It programs debounce/timeout/edge behavior, reads row bitmasks from `KEYP_FULL_CODE_*`, applies a special extra pseudo-column for rows tied to ground (`twl4030_col_xlate()`), rejects ghost states, and reports matrix changes with MSC_SCAN. Integration is as a platform child of the TWL MFD with OF compatible `ti,twl4030-keypad`; the extra-ground-column convention is the main study detail because it changes the effective keymap width beyond the physical column count.

## `sources/bpf-next/drivers/input/keyboard/xtkbd.c`
Minimal XT keyboard serio driver with a fixed 256-entry scancode table. It ignores `0xe0`/`0xe1` prefix bytes rather than building multi-byte state, and otherwise reports EV_KEY/EV_REP transitions directly from the table. Integration is through `SERIO_XT`; the obvious limitation is partial handling of extended XT sequences.

## `sources/bpf-next/drivers/input/matrix-keymap.c`
Shared helper library used by many matrix-keypad drivers in this subset. `matrix_keypad_parse_properties()` reads `keypad,num-rows` and `keypad,num-columns`, while `matrix_keypad_build_keymap()` allocates/fills the expanded scan-code array either from platform `matrix_keymap_data` or from a firmware `linux,keymap` property validated by `matrix_keypad_parse_keymap()`. Integration role is central: it standardizes keymap allocation, EV_KEY setup, and `KEY_RESERVED` cleanup across the platform/I2C keypad drivers shown here.

## `sources/bpf-next/drivers/input/misc/88pm80x_onkey.c`
Marvell 88PM80x ONKEY driver that reports `KEY_POWER` from PMIC status interrupts. Probe requests the PMIC IRQ, registers a single-key input device, and programs long-onkey detection plus an 8-second press interval through PM800 RTC misc registers. Integration is as a platform child of the 88PM800 MFD using regmap and PMIC-specific IRQ helpers; runtime behavior is simple and entirely driven by PMIC interrupt semantics.

## `sources/bpf-next/drivers/input/misc/88pm860x_onkey.c`
Marvell 88PM860x ONKEY input driver. The threaded IRQ reads `PM8607_STATUS_2`, reports `KEY_POWER`, and re-enables long-onkey detection via `PM8607_WAKEUP`; probe selects the correct I2C client from the PM860x core and registers a one-key input device. Integration is as a platform child of the PM860x MFD with simple wakeup-flag PM hooks; the visible code has no explicit error handling on the status read path before reporting.

## `sources/bpf-next/drivers/input/misc/88pm886-onkey.c`
Small Marvell 88PM886 power-key driver. It allocates an input device, requests a threaded IRQ with `IRQF_NO_SUSPEND`, reads `PM886_REG_STATUS1` through parent regmap, masks `PM886_ONKEY_STS1`, and reports `KEY_POWER`. Integration is a platform driver under the 88PM886 MFD; there is no separate PM or wake policy beyond the IRQ flags.

## `sources/bpf-next/drivers/input/misc/Kconfig`
Kconfig menu for miscellaneous input drivers. For this subset it is the build-time entry point for the Marvell onkey drivers (`INPUT_88PM860X_ONKEY`, `INPUT_88PM80X_ONKEY`, `INPUT_88PM886_ONKEY`) plus many unrelated misc-input and haptics options, expressing parent-MFD or bus dependencies and expected module names. Integration-wise, this is the source of which objects in `drivers/input/misc/Makefile` get compiled.

## `sources/bpf-next/drivers/input/misc/Makefile`
Kernel build mapping from Kconfig symbols to object files. Relevant lines here bind `CONFIG_INPUT_88PM860X_ONKEY`, `CONFIG_INPUT_88PM80X_ONKEY`, `CONFIG_INPUT_88PM886_ONKEY`, `CONFIG_INPUT_AB8500_PONKEY`, and `CONFIG_INPUT_AD714X_{I2C,SPI}` to their respective `.o` files. It is pure build integration, but it also confirms module/object naming conventions used by the source files.

## `sources/bpf-next/drivers/input/misc/ab8500-ponkey.c`
AB8500 power-on key driver that translates two named IRQs into `KEY_POWER` press/release transitions. Probe resolves `ONKEY_DBF` and `ONKEY_DBR`, allocates an input device, requests both IRQs, and the handler reports `true` for falling and `false` for rising. Integration is as a platform child of the AB8500 MFD with OF compatible `stericsson,ab8500-ponkey`; the key implementation detail is that state comes from IRQ identity, not a status register read.

## `sources/bpf-next/drivers/input/misc/ad714x-i2c.c`
I2C bus wrapper for the shared AD714x capacitive-touch core. It implements 16-bit big-endian register reads/writes with `i2c_master_send()`/`i2c_master_recv()`, then delegates all higher-level device logic to `ad714x_probe()` and shared PM (`ad714x_pm`). Integration is through I2C ids for multiple AD714x variants and BUS_I2C tagging; most functional behavior is intentionally outside this file.

## `sources/bpf-next/drivers/input/misc/ad714x-spi.c`
SPI bus wrapper for the same AD714x core. It constructs AD714x SPI command words (`AD714x_SPI_CMD_PREFIX`, optional read bit), performs two-transfer reads and paired-word writes, and hands control to `ad714x_probe()` with BUS_SPI. Integration is a plain SPI driver named `ad714x_captouch`; like the I2C wrapper, the visible code is about transport framing, not touch-processing policy.
