## `sources/bpf-next/drivers/input/keyboard/hilkbd.c`
- Purpose: minimal HP HIL keyboard driver for HP300 and some HP700/PA-RISC systems; converts HIL bus packets into Linux input key events.
- Important symbols/config: platform split via `CONFIG_PARISC` vs `CONFIG_HP300`; raw MMIO helpers (`hil_busy`, `hil_status`, `hil_command`, `hil_read_data`); single global `hil_dev`; key translation through `HIL_KEYCODES_SET1`; init path `hil_keyb_init()`, IRQ path `hil_interrupt()`, packet assembly in `handle_status()`/`handle_data()`.
- Dependencies/integration: hooks into Linux input core and legacy platform discovery (`parisc_driver` or direct HP300 init); uses IRQ-driven HIL transport plus busy-wait command writes; exposes `BUS_HIL` device metadata.
- Risks/study notes: global singleton means only one keyboard; `wait_event_interruptible_timeout()` waits on a stack-local waitqueue but no explicit wake-up is visible here, so correctness depends on kernel wait condition recheck rather than wake events; ring buffer pointer wraps with `& 15`, so malformed packets could overwrite earlier bytes.

## `sources/bpf-next/drivers/input/keyboard/hpps2atkbd.h`
- Purpose: header-only scancode-to-keycode table for HP/RDI PS/2 AT-compatible keyboards using raw Set 2 scan codes.
- Important symbols/config: `CONFLICT()` macro switches several ambiguous mappings when `CONFIG_KEYBOARD_ATKBD_RDI_KEYCODES` is enabled; `C_07`, `C_11`, `C_14`, `C_58`, `C_61` encode HP vs RDI conflicts; large static table covers base and escaped scancodes.
- Dependencies/integration: intended for inclusion by another AT keyboard driver; relies on Linux `KEY_*` constants and compile-time selection only.
- Risks/study notes: this file is pure data, but semantics of conflicting keys are build-time fixed, not runtime-detected; literal `255` entry stands out as non-`KEY_*` sentinel and should be treated carefully by consumers.

## `sources/bpf-next/drivers/input/keyboard/imx-sm-bbm-key.c`
- Purpose: SCMI/NXP BBM power-key driver that reports a firmware-managed button through the input subsystem.
- Important symbols/config: `struct scmi_imx_bbm` stores protocol handle, notifier, key state, delayed polling work; debounce/repeat via `DEBOUNCE_TIME`/`REPEAT_INTERVAL`; `scmi_imx_bbm_pwrkey_event()` handles wake/resume edge, `scmi_imx_bbm_pwrkey_check_for_events()` polls `button_get()`.
- Dependencies/integration: depends on SCMI IMX BBM protocol ops and event notifier registration (`SCMI_EVENT_IMX_BBM_BUTTON`); uses PM wakeup (`pm_wakeup_event`, `pm_relax`) and standard input `EV_KEY`.
- Risks/study notes: notifier treats any `is_button` event as a press and relies on delayed polling for release; suspend path only flips `suspended` flag, so missed/nonconforming firmware events could leave `keystate` stale.

## `sources/bpf-next/drivers/input/keyboard/imx_keypad.c`
- Purpose: matrix keypad controller driver for i.MX KPP hardware, with software debounce and row/column scanning.
- Important symbols/config: register set `KPCR/KPSR/KDDR/KPDR`; state tracking in `matrix_stable_state` vs `matrix_unstable_state`; scan logic in `imx_keypad_scan_matrix()`, debounce FSM in timer `imx_keypad_check_for_events()`, IRQ front-end `imx_keypad_irq_handler()`.
- Dependencies/integration: uses `matrix_keypad_build_keymap()`, clock control, platform MMIO IRQ resources, and input open/close hooks to enable scanning only while active; noirq suspend/resume preserves wake capability.
- Risks/study notes: debounce is timer-based and relies on repeated stable scans; open-time sanity check errors out if rows all read active; hardware-specific timing (`udelay(2/5)`) is critical and likely fragile across clocking or electrical issues.

## `sources/bpf-next/drivers/input/keyboard/imx_sc_key.c`
- Purpose: power-key style driver using NXP SCU firmware RPC/interrupts to expose one key through Linux input.
- Important symbols/config: delayed work `check_work` polls SCU RPC `IMX_SC_MISC_FUNC_GET_BUTTON_STATUS`; notifier `imx_sc_key_notify()` schedules debounce on `SC_IRQ_BUTTON` within `SC_IRQ_GROUP_WAKE`; `linux,keycodes` DT property is mandatory.
- Dependencies/integration: depends on SCU IPC handle, SCU IRQ notifier/group enable APIs, and PM wakeup notification; input device is simple `BUS_HOST` single-key device.
- Risks/study notes: only first byte of `msg.state` is trusted because firmware may dirty upper bytes; press events arrive via interrupt but releases depend on repeated polling, so firmware latency affects perceived repeat/release timing.

## `sources/bpf-next/drivers/input/keyboard/ipaq-micro-keys.c`
- Purpose: input frontend for the iPAQ Atmel microcontroller key subdevice.
- Important symbols/config: static `micro_keycodes[]` maps 9 microcontroller key IDs; callback `micro_key_receive()` decodes `msg[0]` high bit as press state and low 7 bits as key index; open/close just attach/detach callbacks on the parent `ipaq_micro`.
- Dependencies/integration: depends on parent MFD driver exposing `struct ipaq_micro` with `lock`, `key`, and `key_data`; uses devm-managed input allocation and PM resume reattachment.
- Risks/study notes: message length is ignored; correctness assumes parent transport always delivers at least one byte and stable key numbering; this driver does not validate parent capability beyond `dev_get_drvdata()`.

## `sources/bpf-next/drivers/input/keyboard/iqs62x-keys.c`
- Purpose: input subdriver for Azoteq IQS62x sensors, mapping proximity/hysteresis/hall/wheel events to keys and switches.
- Important symbols/config: `iqs62x_keys_parse_prop()` consumes `linux,keycodes` and optional child nodes `hall-switch-north/south`; `iqs62x_keys_init()` unmasks only needed event bits depending on product number; notifier `iqs62x_keys_notifier()` translates event bitmap plus interval changes into `EV_KEY`/`EV_SW`.
- Dependencies/integration: sits on top of `iqs62x_core`, `regmap`, and a blocking notifier chain; behavior varies by chip (`IQS620/621/622` vs `IQS624`).
- Risks/study notes: wheel events are edge-like and the driver synthesizes a release immediately after a changed interval; initialization both configures hardware masks and reports initial switch state, so missed reset notifications could desynchronize masks after device reset.

## `sources/bpf-next/drivers/input/keyboard/jornada680_kbd.c`
- Purpose: polled keyboard matrix driver for HP Jornada 620/660/680/690 handhelds.
- Important symbols/config: hardware port constants (`PCCR`..`PLDR`); fixed `jornada_scancodes[]`; low-level scan routine `jornada_scan_keyb()` manually toggles PD/PE lines and reads multiple port groups; poll handler `jornadakbd680_poll()` compares `new_scan` vs `old_scan`.
- Dependencies/integration: uses `input_setup_polling()` instead of IRQs; reports `MSC_SCAN` plus keys through Linux input core.
- Risks/study notes: raw MMIO sequencing and magic register values are entirely platform-specific; table contains literal nonstandard value `249`; only first 128 entries are advertised in `keybit`, while scan buffer length is 18 bytes.

## `sources/bpf-next/drivers/input/keyboard/jornada720_kbd.c`
- Purpose: IRQ-driven keyboard driver for HP Jornada 710/720/728 using an SSP-attached keyboard controller.
- Important symbols/config: `jornada_std_keymap[128]`; ISR `jornada720_kbd_interrupt()` issues `GETSCANKEYCODE`, reads pending key count, then streams scan bytes and reports `(kbd_data & 0x80)` as release.
- Dependencies/integration: requires platform SSP helpers from `mach/jornada720.h` (`jornada_ssp_start/end/byte/inout`) and a falling-edge IRQ; standard input device with `MSC_SCAN`.
- Risks/study notes: bus timeout handling is only a debug message and flush, with no recovery path; keymap includes zeros and duplicate semantics, so invalid scancodes are silently reported against `0` entries if ever seen.

## `sources/bpf-next/drivers/input/keyboard/lkkbd.c`
- Purpose: serio/RS232 driver for DEC LK201/LK401 keyboards, including LED, bell, and keyclick control.
- Important symbols/config: massive `lkkbd_keycode[]`; module params for bell/keyclick volumes and `lk201_compose_is_alt`; detection state via `ignore_bytes` and `id[]`; reinit work `lkkbd_reinit()` sends protocol commands (`REQUEST_ID`, `SET_DEFAULTS`, `ENABLE_LK401`, mode setup).
- Dependencies/integration: attaches as a `serio_driver` with protocol `SERIO_LKKBD`; exposes `EV_KEY`, `EV_LED`, `EV_SND`, `EV_REP`; uses `serio_write()` command channel and async reconnect/reset handling.
- Risks/study notes: key press/release for ordinary scancodes is inferred by toggling current input state, not explicit up/down bytes, so missed events can invert state; connect/disconnect path manually manages `input_get/put_device()` around unregister, worth checking for lifetime assumptions.

## `sources/bpf-next/drivers/input/keyboard/lm8323.c`
- Purpose: combined keypad and PWM/LED driver for the LM8323 I2C keypad controller.
- Important symbols/config: command/register protocol helpers `lm8323_write()`/`lm8323_read()`; keypad path `process_keys()` drains FIFO and maintains `keys_down`; PWM path uses small script VM helpers (`PWM_SET`, `PWM_RAMP`, `PWM_END`, etc.) and per-channel `lm8323_pwm_work()`.
- Dependencies/integration: depends on platform data (`size_x`, `size_y`, keymap, timing, PWM names), I2C IRQ, input subsystem, and LED class devices; exposes sysfs `disable_kp` and per-PWM `time`.
- Risks/study notes: probe/configure path ignores many I2C write failures; keypad active-time workaround is stateful and intended to avoid halt during presses; PWM scheduling mixes interrupt completion with workqueue state and relies on careful locking.

## `sources/bpf-next/drivers/input/keyboard/lm8333.c`
- Purpose: I2C keypad controller driver for LM8333 matrix hardware.
- Important symbols/config: SMBus helpers retry reads/writes up to twice; threaded IRQ `lm8333_irq_thread()` handles keypad FIFO and error IRQs; `lm8333_key_handler()` decodes FIFO bytes into `(pressed, code)` and reports `MSC_SCAN`.
- Dependencies/integration: requires `lm8333_platform_data`, especially matrix keymap and optional debounce/active timings; uses `matrix_keypad_build_keymap()`.
- Risks/study notes: probe validates `active_time / 3 > debounce_time / 3`, reflecting chip register granularity; error handling drains FIFO on overflow but otherwise only logs, so lost events remain possible under heavy key activity.

## `sources/bpf-next/drivers/input/keyboard/locomokbd.c`
- Purpose: keyboard driver for Sharp Zaurus LoCoMo hardware, using IRQ-on-press plus timer-based rescans for release detection.
- Important symbols/config: fixed `locomokbd_keycode[]`; matrix helpers manipulate LoCoMo registers (`LOCOMO_KSC`, `LOCOMO_KIC`, `LOCOMO_KIB`); `locomokbd_scankeyboard()` scans 8 columns × 16 rows and implements long-press suspend behavior on `KEY_ESC`.
- Dependencies/integration: locomo bus driver, raw MMIO, IRQ plus timer; input device advertises `EV_KEY`, `EV_REP`, and `EV_PWR`.
- Risks/study notes: long-press suspend is implemented in software using scan cadence and `count_cancel`; driver reports every scanned key each pass instead of edge-only filtering, relying on input core deduplication semantics.

## `sources/bpf-next/drivers/input/keyboard/lpc32xx-keys.c`
- Purpose: matrix keypad driver for the LPC32xx key scan interface.
- Important symbols/config: device-tree parsing requires square matrix and custom properties `nxp,debounce-delay-ms` and `nxp,scan-delay-ms`; IRQ path `lpc32xx_kscan_irq()` reads per-column state registers and diffs against `lastkeystates`.
- Dependencies/integration: platform MMIO + clock + IRQ, Linux matrix keypad helpers, open/close hooks to gate clock usage, simple suspend/resume with input mutex.
- Risks/study notes: hardware only supports square matrices here because DT parser rejects `rows != columns`; initial register programming happens during probe with clock temporarily enabled, but key state buffer starts zeroed, so first IRQ determines baseline.

## `sources/bpf-next/drivers/input/keyboard/maple_keyb.c`
- Purpose: Dreamcast Maple bus keyboard driver with periodic poll callback tied to Maple/VBLANK timing.
- Important symbols/config: `dc_kbd_keycode[256]` maps HID-like scancodes; `dc_scan_kbd()` handles modifier byte `new[0]` separately and diffs six-key rollover arrays `old[2..7]` vs `new[2..7]`; `dc_kbd_callback()` is the poll completion hook.
- Dependencies/integration: Maple subsystem (`maple_getcond_callback`), input core with `EV_KEY`, `EV_REP`, `MSC_SCAN`, and a global mutex used only for teardown coordination.
- Risks/study notes: logic for new key presses uses `ptr = memchr(old+2, new[i], 6)` and treats non-NULL as a press condition, which looks suspicious because presence in old buffer usually means no change; polling at `HZ/50` limits responsiveness and rollover fidelity.

## `sources/bpf-next/drivers/input/keyboard/matrix_keypad.c`
- Purpose: generic GPIO matrix keypad driver used by many boards with row IRQs and software scanning/debounce.
- Important symbols/config: `struct matrix_keypad` tracks GPIO descriptors, per-column last state, wake IRQ bitmap, delays, and `drive_inactive_cols`; scan worker `matrix_keypad_scan()` toggles columns and diffs `last_key_state`; IRQ handler disables row IRQs and schedules delayed scan.
- Dependencies/integration: device properties control debounce and scan delays, `matrix_keypad_build_keymap()` populates keymap, optional wakeup via `wakeup-source/linux,wakeup`; open/close manages scan lifecycle rather than clocks.
- Risks/study notes: correctness depends on electrical behavior when inactive columns are set Hi-Z vs driven low; rescan-after-scan logic compares initial and final row state to catch races, which is subtle but important for avoiding missed transitions.

## `sources/bpf-next/drivers/input/keyboard/max7359_keypad.c`
- Purpose: MAX7359 I2C key switch controller driver for an 8×8 matrix.
- Important symbols/config: one-byte FIFO event decode in threaded IRQ (`row`, `col`, `release` from `MAX7359_REG_KEYFIFO`); power behavior via `max7359_take_catnap()` and `max7359_fall_deepsleep()`; `max7359_initialize()` enables release/wakeup reporting.
- Dependencies/integration: expects platform keymap data, I2C SMBus access, threaded low-level IRQ, matrix keypad helper, and uses input open/close to change autosleep depth.
- Risks/study notes: device detection is weak and only checks initial FIFO read succeeds; IRQ thread processes a single FIFO entry per interrupt, so burst behavior relies on hardware reasserting IRQ until drained.

## `sources/bpf-next/drivers/input/keyboard/max7360-keypad.c`
- Purpose: keypad child driver for the MAX7360 MFD, handling matrix events via regmap and parent-provided interrupt.
- Important symbols/config: firmware parsing via `matrix_keypad_parse_properties()` on `dev->parent`; custom keymap reader `max7360_keypad_build_keymap()` loads `linux,keymap`; hardware init programs debounce and interrupt timing bits.
- Dependencies/integration: depends on parent MFD regmap, IRQ named `"intk"`, Linux wake IRQ helpers, and input open/close toggling `MAX7360_CFG_SLEEP`.
- Risks/study notes: FIFO overflow handling explicitly polls until the overflow marker disappears; property usage is split between child and parent devices, so DT binding shape matters; probe initializes hardware after input registration, which is fine but means partially live input exists if later init fails.

## `sources/bpf-next/drivers/input/keyboard/mpr121_touchkey.c`
- Purpose: capacitive touchkey driver for Freescale/NXP MPR121, supporting interrupt or polling mode.
- Important symbols/config: `mpr121_phys_init()` writes threshold/filter/autoconfig registers and enables `keycount | ELECTRODE_CONF_QUICK_CHARGE`; `mpr_touchkey_report()` reads 12-bit touch status, diffs against `statusbits`, and reports `MSC_SCAN` plus keys.
- Dependencies/integration: uses I2C SMBus, regulator-managed `vdd`, DT/property-provided `linux,keycodes`, optional `poll-interval`, and standard input registration.
- Risks/study notes: threshold init loop runs `i <= MPR121_MAX_KEY_COUNT`, i.e. 13 iterations, which is notable against the nominal 12-key device; resume writes only `keycount` back to `ELECTRODE_CONF_ADDR`, dropping the quick-charge bit set during initial configuration.

## `sources/bpf-next/drivers/input/keyboard/mt6779-keypad.c`
- Purpose: MediaTek keypad controller driver reading packed key state memory and translating to matrix events.
- Important symbols/config: state registers read through regmap bulk read from `MTK_KPD_MEM`; `calc_row_col` function pointer supports `mediatek,keys-per-group` modes 1 or 2; debounce configured in `MTK_KPD_DEBOUNCE`; matrix dimensions programmed into `MTK_KPD_SEL`.
- Dependencies/integration: platform MMIO wrapped in regmap, input matrix helper, mandatory keypad clock `"kpd"`, threaded IRQ, DT properties for rows/cols/debounce/wakeup.
- Risks/study notes: register bits are active-low (`1` means not pressed); code ignores upper 16 bits of each 32-bit MEM register; no PM callbacks are visible, so clock remains enabled for device lifetime via `devm_clk_get_enabled()`.

## `sources/bpf-next/drivers/input/keyboard/mtk-pmic-keys.c`
- Purpose: PMIC-resident key driver for various MediaTek PMICs, typically power/home keys plus optional long-press reset configuration.
- Important symbols/config: SoC-specific register descriptions in `struct mtk_pmic_regs`; per-key metadata in `mtk_pmic_keys_info`; shared threaded handler reads debounce/status register and infers `pressed = !key_deb`; `mtk_pmic_keys_lp_reset_setup()` programs long-press reset mode and timeout from DT.
- Dependencies/integration: child platform device of MT6397-family MFD, regmap access, per-key child nodes with `linux,keycodes`, IRQ names (`powerkey`, `homekey`, optionally `_r` release IRQs), input core, wake IRQ suspend/resume.
- Risks/study notes: `mt6357_regs` homekey `rst_en_mask` is initialized to `MTK_PMIC_HOMEKEY_INDEX`, which looks inconsistent with other chips and may be intentional or a bug; driver assumes child-node order matches PWRKEY then HOMEKEY register slots.

## `sources/bpf-next/drivers/input/keyboard/newtonkbd.c`
- Purpose: simple serio driver for Apple Newton keyboards over RS232-like transport.
- Important symbols/config: fixed 128-entry `nkbd_keycode[]`; ISR masks with `NKBD_KEY` and interprets `NKBD_PRESS` as press flag; special byte `0xe7` is treated as end of init sequence and logged.
- Dependencies/integration: attaches via `SERIO_NEWTON`, registers a plain `EV_KEY|EV_REP` input device, no LED or command channel.
- Risks/study notes: unknown/non-mapped scancodes are silently ignored except `0xe7`; driver trusts transport framing completely and has no reset or reinit logic.

## `sources/bpf-next/drivers/input/keyboard/nspire-keypad.c`
- Purpose: TI-Nspire keypad matrix driver backed by dedicated keypad scan hardware.
- Important symbols/config: MMIO registers `KEYPAD_SCAN_MODE`, `KEYPAD_CNTL`, `KEYPAD_INT*`, `KEYPAD_DATA`; open path computes scan timing from clock rate and DT `scan-interval`/`row-delay`; IRQ handler diffs per-row bitmaps from hardware memory.
- Dependencies/integration: DT-only platform device, clocked keypad block, `matrix_keypad_build_keymap()`, standard IRQ-driven input device.
- Risks/study notes: probe temporarily enables clock just to clear/disable interrupts; debug print at end swaps `row_delay` and `scan_interval` positions; active-low handling flips row bits in software rather than via GPIO polarity.

## `sources/bpf-next/drivers/input/keyboard/omap-keypad.c`
- Purpose: legacy OMAP1 MPUIO keypad driver using IRQ plus tasklet/timer-based rescans.
- Important symbols/config: global state (`keypad_state`, `kp_enable`, `kp_cur_group`, global `kp_tasklet`); `omap_kp_scan_keypad()` manually drives columns via MPUIO registers; tasklet diffs new state and reports keys from matrix keymap, with optional old board “group” filtering via `GROUP_MASK`.
- Dependencies/integration: requires legacy `omap_kp_platform_data`, MPUIO register access, sysfs attribute `enable`, input core with optional repeat.
- Risks/study notes: heavy use of globals means effectively one instance and shared enable/tasklet state; tasklet data is repointed at probe, making multi-device support unsafe; code still carries legacy board-learning mode scaffolding.

## `sources/bpf-next/drivers/input/keyboard/omap4-keypad.c`
- Purpose: OMAP4/OMAP5 keypad controller driver with runtime PM and erratum handling for missed key-up events.
- Important symbols/config: revision-aware register access (`reg_offset`, `irqreg_offset`); scan state in `u64 keys`; threaded IRQ reads `FULLCODE31_0/63_32`; runtime suspend callback forces release of stuck keys after hardware auto-idles to mitigate erratum i689.
- Dependencies/integration: DT matrix properties, clock `fck`, runtime PM autosuspend, wake IRQ support, matrix keymap helper, input open/close.
- Risks/study notes: debounce is hardcoded to 16 ms to satisfy erratum; only `rows * 8` bits are iterated in report path because hardware stores 8 columns per row chunk; PM sequencing is central to correctness because IRQ thread resumes the device on demand.

## `sources/bpf-next/drivers/input/keyboard/opencores-kbd.c`
- Purpose: minimal platform driver for the OpenCores keyboard controller.
- Important symbols/config: ISR reads one byte from MMIO data port and directly reports `c & 0x7f` as keycode with MSB indicating release; `keycodes[i] = i`, assuming controller scancodes match Linux key codes.
- Dependencies/integration: simple MMIO + IRQ platform device, no matrix helper, no custom configuration.
- Risks/study notes: mapping assumption is unusually strong and only valid if hardware really emits Linux keycode-compatible set; no `MSC_SCAN` reporting, buffering, or error handling for protocol anomalies.

## `sources/bpf-next/drivers/input/keyboard/pinephone-keyboard.c`
- Purpose: I2C driver for the PinePhone keyboard accessory, including key scanning, FN-layer remapping, CRC validation, and an optional pass-through SMBus adapter.
- Important symbols/config: fixed 6×12 physical matrix plus second virtual FN layer in `ppkb_keymap`; `ppkb_update()` reads `PPKB_SCAN_CRC` block, validates CRC-8, diffs double buffers, and preserves per-key FN state for release mapping; `ppkb_adap_smbus_xfer()` tunnels SMBus operations through keyboard firmware commands.
- Dependencies/integration: regulator `vbat`, I2C IRQ, matrix keypad helper, optional child OF node `"i2c"` creating an adapter, input open/close toggling `PPKB_SYS_CONFIG_DISABLE_SCAN`.
- Risks/study notes: FN handling is subtle and stateful by column/row to ensure releases use the same logical layer as presses; probe disables scanning by default for power saving, so no events flow until input device is opened.

## `sources/bpf-next/drivers/input/keyboard/pmic8xxx-keypad.c`
- Purpose: Qualcomm PMIC keypad matrix driver for PM8058/PM8921-style hardware with recent/old scan buffers and ghost-key detection.
- Important symbols/config: register protocol around `KEYP_CTRL`, `KEYP_SCAN`, `KEYP_RECENT_DATA`, `KEYP_OLD_DATA`; synchronous read sequence in `pmic8xxx_chk_sync_read()`/`pmic8xxx_kp_read_matrix()`; event-count handling in `pmic8xxx_kp_scan_matrix()` distinguishes one event, two gray-coded events, and overflow/loss; separate stuck-key IRQ path.
- Dependencies/integration: parent regmap from PMIC MFD, DT matrix properties plus scan-delay/row-hold/debounce, matrix keymap helper, two IRQs (`sense` and `stuck`), input open/close enables/disables controller.
- Risks/study notes: matrix bits are active-low, so scan code paths invert semantics carefully; ghost-key detection suppresses reporting on ambiguous multi-key patterns; timing parameters are tightly constrained and quantized to hardware-supported units.
