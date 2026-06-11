## `sources/bpf-next/drivers/watchdog/bd9576_wdt.c`
- Purpose: ROHM BD9576MUF/BD9573MUF platform watchdog driver using two GPIOs for enable/ping plus PMIC regmap programming for watchdog mode selection.
- Key symbols/config: `struct bd9576_wdt_priv`, module param `nowayout`, `rohm,hw-timeout-ms` property, GPIO names `rohm,watchdog-enable` and `rohm,watchdog-ping`, timeout helpers `find_closest_fast()/find_closest_slow*()`, `bd957x_set_wdt_mode()` programming `BD957X_REG_WDT_CONF`.
- Dependencies/integration: depends on parent MFD exposing a `regmap` and firmware node GPIOs; registers a `watchdog_device` with only start/stop/ping ops, fixed userspace timeout `WATCHDOG_TIMEOUT`, hardware heartbeat bounds derived from DT.
- Risks/study notes: timeout encoding is quantized and can reject unsupported windows; “window mode” is selected when two timeout values are supplied; stop fully disables via GPIO unless `nowayout`; driver never exposes `set_timeout`, so runtime timeout changes rely on watchdog core heartbeat pacing rather than reprogramming hardware.

## `sources/bpf-next/drivers/watchdog/bd96801_wdt.c`
- Purpose: ROHM BD96801 watchdog driver with regmap-controlled start/stop/ping, configurable slow/window mode, optional IRQ-triggered emergency restart, and bootloader-configured state reuse.
- Key symbols/config: `struct wdtbd96801`, module param `nowayout`, property `rohm,hw-timeout-ms`, action property `rohm,wdg-action` (`prstb` or `intb-only`), helpers `bd96801_set_wdt_mode()` and `bd96801_set_heartbeat_from_hw()`.
- Dependencies/integration: parent MFD/regmap from `rohm-bd96801.h`; probe reads `BD96801_REG_WD_CONF` and either preserves active hardware config (`WDOG_HW_RUNNING`) or initializes from DT; optional IRQ `"bd96801-wdg"` requests a threaded handler that calls `emergency_restart()`.
- Risks/study notes: Q&A mode is explicitly unsupported and aborts probe if already enabled; timeout selection is discretized and can clamp upward; IRQ handler returns `IRQ_NONE` after forcing restart, which is unusual but likely irrelevant once restart proceeds; runtime timeout changes are not implemented through watchdog ops.

## `sources/bpf-next/drivers/watchdog/booke_wdt.c`
- Purpose: PowerPC Book-E watchdog using Book-E timer control/status SPRs and cross-CPU programming so each core’s watchdog state matches.
- Key symbols/config: module params `booke_wdt_enabled`, `booke_wdt_period`, `nowayout`; `period_to_sec()` / `sec_to_period()` convert Book-E watchdog period encoding; `on_each_cpu()` is used for set/ping/enable/disable paths.
- Dependencies/integration: architecture-specific headers `asm/reg_booke.h`, `asm/time.h`; single static `watchdog_device` registered at module init, not platform-bound; max timeout differs for `CONFIG_PPC_E500`.
- Risks/study notes: watchdog programming is per-CPU and must succeed coherently; disable is really “clear enable bits / maximize effective disable” because some control bits are sticky; timeout math differs materially between E500 and non-E500, so period interpretation is architecture-sensitive.

## `sources/bpf-next/drivers/watchdog/cadence_wdt.c`
- Purpose: Cadence/Xilinx MMIO watchdog driver that programs prescaler/counter registers, supports either reset-on-timeout or IRQ notification, and handles suspend/resume.
- Key symbols/config: `struct cdns_wdt`, params `wdt_timeout` and `nowayout`, `reset-on-timeout` DT boolean, prescaler selection constants, `cdns_wdt_start()` computing `count` from clock rate and timeout.
- Dependencies/integration: needs mapped register resource, input clock via `devm_clk_get_enabled()`, optional IRQ if not reset mode; registers watchdog core ops including `set_timeout`.
- Risks/study notes: driver chooses only `512` or `4096` prescaler based on clock threshold; start rewrites full hardware state each time; `cdns_wdt_stop()` writes a constant key-only value rather than read-modify-write of ZMR, so understanding hardware write semantics matters; suspend disables clock only when watchdog is active.

## `sources/bpf-next/drivers/watchdog/cgbc_wdt.c`
- Purpose: Congatec Board Controller watchdog driver using controller command packets instead of direct MMIO/register access.
- Key symbols/config: `struct cgbc_wdt_cmd_cfg` packed 15-byte command, params `timeout`, `pretimeout`, `nowayout`, commands `CGBC_WDT_CMD_INIT`/`TRIGGER`, and pretimeout-triggered action encoding in `cgbc_wdt_start()`.
- Dependencies/integration: depends on parent CGBC MFD and `cgbc_command()` transport; watchdog ops support start/stop/ping/set_timeout/set_pretimeout; hardware timeout units are milliseconds packed into 24-bit little-endian byte arrays.
- Risks/study notes: timeout and pretimeout are recomposed into two phases (`timeout - pretimeout`, then `pretimeout`); if timeout is reduced below pretimeout, pretimeout is silently reset to zero; action encoding is numeric/opaque in this file, so controller protocol definitions in the MFD layer are important follow-up context.

## `sources/bpf-next/drivers/watchdog/cpwd.c`
- Purpose: Legacy Sun CP1400/CP1500 triple-watchdog driver exposing misc devices and Solaris-compatible ioctls, with workarounds for defective PLD interrupt masking on some boards.
- Key symbols/config: global singleton `cpwd_device`, three minors `WD0/1/2`, per-device `miscdevice`, PLD/timer register layout, broken-hardware workaround state `WD_STAT_BSTOP` plus global timer `cpwd_timer`.
- Dependencies/integration: platform OF driver maps shared register block, reads `/options` Open Firmware properties such as `watchdog-enable?`, `watchdog-reboot?`, `watchdog-timeout`; uses custom ioctls (`WIOCGSTAT`, `WIOCSTART`, `WIOCSTOP`) in addition to standard watchdog ioctls.
- Risks/study notes: this is not watchdog-core based; driver is singleton and global-state heavy; `cpwd_write()` uses `iminor(inode)` directly as an index even though other code uses `minor - WD0_MINOR`, so review that path carefully; broken CP1400 support depends on periodic software rearming of “stopped” timers.

## `sources/bpf-next/drivers/watchdog/cros_ec_wdt.c`
- Purpose: ChromeOS EC watchdog frontend that proxies watchdog commands to the embedded controller via `EC_CMD_HANG_DETECT`.
- Key symbols/config: `union cros_ec_wdt_data`, default timeout `30s`, EC commands `GET_STATUS`, `SET_TIMEOUT`, `RELOAD`, `CANCEL`, `CLEAR_STATUS`; `cros_ec_wdt_send_cmd()` builds a `cros_ec_command`.
- Dependencies/integration: depends on parent `cros_ec_dev` and EC protocol headers; probe reads boot status from EC, maps `EC_HANG_DETECT_AP_BOOT_EC_WDT` to `WDIOF_CARDRESET`, then clears status and registers a watchdog device.
- Risks/study notes: actual timeout limits come from EC protocol constants, not this driver; start/stop/ping failures are only debug-logged except during probe; suspend/resume explicitly stop/restart the EC watchdog if active.

## `sources/bpf-next/drivers/watchdog/da9052_wdt.c`
- Purpose: Dialog DA9052 PMIC watchdog driver using PMIC register updates to program coarse timeout selections and feed the watchdog.
- Key symbols/config: `da9052_wdt_maps[]` maps user-visible seconds to register selectors, `DA9052_TWDMIN` minimum safe ping window, params `nowayout` and `timeout`, `jpast` stores last timeout programming time.
- Dependencies/integration: parent `struct da9052` MFD device with `da9052_reg_update/read`; probe derives bootstatus from PMIC fault log bits for watchdog/overheat/undervoltage conditions.
- Risks/study notes: ping path tries to respect minimum watchdog window but uses `mdelay(msec)` when `msec < DA9052_TWDMIN`, which appears inverted if the intent was to wait the *remaining* time; timeout changes require disable, `udelay(150)`, then re-enable; supported timeout values are sparse.

## `sources/bpf-next/drivers/watchdog/da9055_wdt.c`
- Purpose: Dialog DA9055 PMIC watchdog driver with discrete timeout selector programming and simple ping/start/stop operations.
- Key symbols/config: `da9055_wdt_maps[]` includes `0` for disable and sparse second values, `DA9055_TWDMIN` enforced by unconditional `mdelay(256)` before ping, module param `nowayout`.
- Dependencies/integration: parent `struct da9055` MFD with `da9055_reg_update`; probe immediately stops the watchdog before registering the watchdog device.
- Risks/study notes: no dynamic timeout init from module param/DT beyond default `4s`; ping always blocks for 256 ms; stop is implemented by programming timeout selector `0`, so set_timeout semantics are tightly coupled to start/stop state.

## `sources/bpf-next/drivers/watchdog/da9062_wdt.c`
- Purpose: Dialog DA9062/DA9061 PMIC watchdog driver with watchdog-core integration, restart handler, optional suspend-time software power-management behavior, and timeout quantization.
- Key symbols/config: `wdt_timeout[]`, `dlg,use-sw-pm` device property, `da9062_wdt_update_timeout_register()` disables watchdog, waits 150–300 µs, then writes selector; `da9062_wdt_restart()` bypasses regmap and uses unlocked SMBus access.
- Dependencies/integration: parent `struct da9062` with regmap and I2C device; probe reads current hardware timeout, preserves bootloader-enabled watchdog by setting `WDOG_HW_RUNNING`, sets restart priority 128, and exposes PM callbacks conditioned by `use_sw_pm`.
- Risks/study notes: `use_sw_pm` only affects suspend/resume, not normal runtime; ping is suppressed during late shutdown/reboot to avoid blocking restart handler I2C access; timeout requests are rounded up to the next supported selector.

## `sources/bpf-next/drivers/watchdog/da9063_wdt.c`
- Purpose: Dialog DA9063 PMIC watchdog driver, similar to DA9062 but using DA9063 register definitions and `struct da9063` state.
- Key symbols/config: `wdt_timeout[]`, `DA9063_RESET_PROTECTION_MS`, `da9063_wdt_update_timeout()` disables then re-enables watchdog to change timeout, restart path uses raw SMBus write of `DA9063_SHUTDOWN`.
- Dependencies/integration: parent `struct da9063`, regmap, optional `dlg,use-sw-pm`; probe reads preconfigured timeout, calls `watchdog_init_timeout()`, then always calls `da9063_wdt_set_timeout()` to normalize the buffered timeout value.
- Risks/study notes: `set_timeout()` only touches hardware if watchdog is active, otherwise it just updates buffered `wdd->timeout`; like DA9062, ping is suppressed after `SYSTEM_RUNNING`; restart/suspend behavior relies on low-level I2C access rather than regmap in late stages.

## `sources/bpf-next/drivers/watchdog/davinci_wdt.c`
- Purpose: TI DaVinci/Keystone watchdog driver programming a 64-bit timer/watchdog block directly.
- Key symbols/config: `DEFAULT_HEARTBEAT`, `MAX_HEARTBEAT`, register set `TIM12/TIM34/PRD12/PRD34/TCR/TGCR/WDTCR`, two-key service/start sequences `WDKEY_SEQ0/SEQ1`.
- Dependencies/integration: needs MMIO resource and enabled clock; watchdog ops include `restart` and `get_timeleft`; driver forces `nowayout` via `watchdog_set_nowayout(wdd, 1)`.
- Risks/study notes: `.stop` is wired to `davinci_wdt_ping`, so “stop” only services the watchdog because hardware cannot really be stopped once active; timeout programming writes 64-bit period split across 32-bit registers; no explicit suspend/resume support is present.

## `sources/bpf-next/drivers/watchdog/db8500_wdt.c`
- Purpose: ST-Ericsson DB8500 watchdog wrapper over PRCMU firmware APIs controlling the A9 watchdogs.
- Key symbols/config: param `timeout`, `nowayout`, fixed global `watchdog_device db8500_wdt`, PRCMU calls `enable/disable/kick/load/config_a9wdog`.
- Dependencies/integration: depends entirely on `linux/mfd/dbx500-prcmu.h`; probe disables “auto off on sleep”, loads initial timeout in milliseconds, and registers a single watchdog device.
- Risks/study notes: `db8500_wdt_set_timeout()` restarts hardware but does not update `wdd->timeout` in this file; global `timeout` variable is reset to 600 in probe, overriding module-param value at least locally; suspend/resume fully reconfigure watchdog around CPU1 sleep behavior.

## `sources/bpf-next/drivers/watchdog/diag288_wdt.c`
- Purpose: s390/z watchdog using DIAG 288 hypervisor/LPAR interface, with optional z/VM CP command and conceal option.
- Key symbols/config: module params `cmd`, `conceal`, `nowayout`; helpers `diag288()`/`diag288_str()` convert command buffer to EBCDIC uppercase; watchdog ops map start/ping/stop to `WDT_FUNC_INIT`, `CHANGE`, `CANCEL`.
- Dependencies/integration: architecture-specific interfaces `asm/diag288.h`, `asm/machine.h`; only initializes on `S390_CPU_FEATURE_D288`; allocates command buffer only for z/VM mode.
- Risks/study notes: behavior diverges between VM and LPAR, especially ping semantics (`INIT` vs `CHANGE`); command text is unsupported/meaningless on LPAR; no platform device layer, only module init/exit with direct watchdog registration.

## `sources/bpf-next/drivers/watchdog/digicolor_wdt.c`
- Purpose: Conexant Digicolor watchdog using a timer block where watchdog mode is enabled through control bits and count register programming.
- Key symbols/config: `dc_wdt_set()` writes control-count-control sequence under spinlock, module param `timeout`, register offsets `TIMER_A_CONTROL`/`COUNT`, restart writes count `1` then delays.
- Dependencies/integration: needs MMIO resource and a clock; global static `watchdog_device dc_wdt_wdd` is reused across probe instances, implying practical single-instance assumption.
- Risks/study notes: `max_timeout` is computed from current clock rate and `U32_MAX`; stop just zeros control without locking; use of a static global watchdog device would be problematic for multiple devices.

## `sources/bpf-next/drivers/watchdog/dw_wdt.c`
- Purpose: Full-featured Synopsys DesignWare watchdog driver supporting fixed/custom TOP tables, optional pretimeout IRQ mode, reset-controller-based stop, restart, PM save/restore, and debugfs register inspection.
- Key symbols/config: `struct dw_wdt`, 16 TOP slots, `dw_wdt_handle_tops()` sorts timeout encodings by effective duration, `snps,watchdog-tops` DT property, optional IRQ enabling `WDIOF_PRETIMEOUT`, module param `nowayout`.
- Dependencies/integration: needs MMIO resource, mandatory timer clock and optional APB clock, optional shared reset control, optional IRQ, OF match `snps,dw-wdt`; probe reads hardware component parameter register to decide fixed vs custom TOP behavior.
- Risks/study notes: hardware cannot truly stop without reset control; without reset control `stop()` marks `WDOG_HW_RUNNING` and returns success; timeout handling is subtle in IRQ mode because actual reset occurs after two TOP intervals; suspend blindly saves/restores raw registers and clocks, so any external reset side effects are outside this file.

## `sources/bpf-next/drivers/watchdog/ebc-c384_wdt.c`
- Purpose: ISA-style watchdog for WinSystems EBC-C384 SBC using fixed I/O ports and DMI platform gating.
- Key symbols/config: ports `BASE_ADDR 0x564`, `CFG_ADDR`, `PET_ADDR`; module params `nowayout`, `timeout`; timeouts over `255s` switch to minute resolution with max `15300s`.
- Dependencies/integration: ISA driver only loads if `DMI_BOARD_NAME` matches `"EBC-C384 SBC"`; probe requests I/O region, allocates a watchdog device, and registers it.
- Risks/study notes: there is no explicit ping op; start writes current timeout to `PET_ADDR`, stop writes `0`; `set_timeout()` also changes resolution mode via `CFG_ADDR`, so timeout rounding above 255 seconds is expected and visible in `wdev->timeout`.

## `sources/bpf-next/drivers/watchdog/ep93xx_wdt.c`
- Purpose: Cirrus EP93xx watchdog driver for a hardware watchdog with extremely short real heartbeat, relying on watchdog core auto-ping support.
- Key symbols/config: params `nowayout`, `timeout`; magic write values `0xaaaa` (start), `0xaa55` (stop), `0x5555` (ping); `max_hw_heartbeat_ms = 200`.
- Dependencies/integration: platform MMIO driver; probe reads watchdog register for bootstatus and informational flag `(val & 0x08)` about nCS1 disable.
- Risks/study notes: exposed userspace timeout defaults to `30s`, but hardware heartbeat is only `200ms`, so watchdog core must service it frequently; there is no `set_timeout` op because hardware timeout is effectively fixed and bridged in software.

## `sources/bpf-next/drivers/watchdog/eurotechwdt.c`
- Purpose: Legacy misc-device watchdog driver for Eurotech CPU-1220/1410/1420 boards through SMSC Super I/O programming and optional interrupt-on-timeout.
- Key symbols/config: module params `io`, `irq`, `ev`, `nowayout`; Super I/O helpers `eurwdt_unlock_chip()`, `eurwdt_activate_timer()`, timeout register programming in seconds, reboot notifier to disable watchdog on shutdown.
- Dependencies/integration: not watchdog-core based; uses direct port I/O, misc `/dev/watchdog`, raw ioctl handling, and interrupt handler that may call `emergency_restart()`.
- Risks/study notes: hardware probing is manual and parameter-driven; event mode `"int"` vs reboot changes output configuration; close semantics depend on magic `'V'`; no resource or state isolation for multiple devices.

## `sources/bpf-next/drivers/watchdog/exar_wdt.c`
- Purpose: Exar/MaxLinear XR28V38x watchdog driver that first scans Super I/O configuration ports for supported UART/watchdog chips, then spawns platform devices for each discovered watchdog runtime port.
- Key symbols/config: detection helpers `exar_detect()`, runtime I/O registers `WDT_CTRL`/`WDT_VAL`, timeout units seconds vs minutes, module params `timeout`, `nowayout`, platform-private `struct wdt_priv`.
- Dependencies/integration: Super I/O config access via enter keys and ports `0x2e/0x4e`; runtime watchdog uses I/O resource registered through `platform_device_register_resndata`; probe configures default WDT behavior and registers a watchdog device.
- Risks/study notes: discovery is unusual: module init scans hardware, creates child platform devices, then probes them; `set_timeout()` re-arms hardware if `watchdog_hw_running()`; stop uses a deliberate two-value sequence to avoid accidental “double write arms watchdog” semantics.

## `sources/bpf-next/drivers/watchdog/f71808e_wdt.c`
- Purpose: Fintek Super-I/O watchdog driver supporting many chip variants with chip-specific watchdog output pin muxing, optional pulse output mode, and module-load auto-start.
- Key symbols/config: module params `force_id`, `timeout`, `pulse_width`, `f71862fg_pin`, `nowayout`, `start_withtimeout`; `struct fintek_wdt` stores chip type and precomputed timer/pulse configuration; `fintek_wdt_find()` identifies supported Super I/O IDs.
- Dependencies/integration: init scans common Super I/O ports, registers a synthetic platform device with chip-type pdata, then probe uses Super I/O config space to clear timeout status and register a watchdog device.
- Risks/study notes: chip-specific start path changes unrelated mux/function registers and is easy to regress; global module params influence pin routing and pulse semantics; supported timeout granularity changes to minutes above 255 seconds; static platform device model assumes one detected watchdog.

## `sources/bpf-next/drivers/watchdog/ftwdt010_wdt.c`
- Purpose: Faraday FTWDT010 watchdog driver with optional interrupt “bark” pretimeout and restart support.
- Key symbols/config: register block `WDLOAD/WDRESTART/WDCR`, fixed 5 MHz clock assumption (`WDT_CLOCK`), `ftwdt010_enable()` programs load/restart/control bits, optional IRQ toggles `WDCR_WDINTR`.
- Dependencies/integration: platform MMIO driver with OF match `faraday,ftwdt010` and `cortina,gemini-watchdog`; probe disables bootloader-enabled watchdog before registering, and IRQ presence enables pretimeout notification behavior internally.
- Risks/study notes: timeout math hardcodes 5 MHz rather than reading a clock; interrupt handler only notifies pretimeout and does not clear/ack anything in this file; suspend always clears `WDCR_ENABLE`, resume re-enables only if watchdog core thinks the device is active.

## `sources/bpf-next/drivers/watchdog/gef_wdt.c`
- Purpose: GE FPGA watchdog userspace driver exposing `/dev/watchdog` and programming a big-endian watchdog configuration register.
- Key symbols/config: global MMIO pointer `gef_wdt_regs`, `gef_wdt_toggle_wdc()` toggles either enable or service 2-bit fields, timeout expressed as `gef_wdt_count = (timeout * bus_clk) >> 8`, module param `nowayout`.
- Dependencies/integration: OF platform device with compatible `gef,fpga-wdt`; uses `fsl_get_sys_freq()` for bus clock estimate; misc device and classic ioctl interface instead of watchdog core.
- Risks/study notes: only one watchdog instance supported due to global state; bus clock default is `133` “in MHz” but stored as plain integer and used directly in timeout math, so unit interpretation is hardware-specific; `wdt_status` mostly reports keepalive activity, not hardware fault state.

## `sources/bpf-next/drivers/watchdog/geodewdt.c`
- Purpose: AMD Geode GX/LX watchdog using CS5535/CS5536 MFGPT timer hardware, exposed through misc `/dev/watchdog`.
- Key symbols/config: params `timeout`, `nowayout`; timer setup through `cs5535_mfgpt_*` helpers; flags `WDT_FLAGS_OPEN` and `WDT_FLAGS_ORPHAN`; comparator 2 reset event drives reboot.
- Dependencies/integration: synthetic platform device plus platform driver probe; no watchdog core usage; heartbeat limited to `1..131s`.
- Risks/study notes: close semantics can orphan an armed watchdog across file closes/module refs; open path module-ref handling differs when reopening after orphan state; timeout programming is direct timer comparator programming, not abstracted through watchdog core.

## `sources/bpf-next/drivers/watchdog/gpio_wdt.c`
- Purpose: Generic GPIO-driven watchdog driver for external watchdog chips that either require output toggling or a pulse on a GPIO.
- Key symbols/config: property `hw_algo` (`toggle` or `level`), property `hw_margin_ms`, boolean property `always-running`, module param `nowayout`, `gpio_wdt_disable()` semantics differ by algorithm.
- Dependencies/integration: platform/OF driver with compatible `linux,wdt-gpio`; probe obtains one GPIO descriptor, uses watchdog core with start/stop/ping only, and relies on `max_hw_heartbeat_ms` for software-managed long timeouts.
- Risks/study notes: `always-running` means stop does not disable hardware and leaves `WDOG_HW_RUNNING` set; toggle mode switches the GPIO back to input on disable; invalid `hw_margin_ms` rejects probe, so DT correctness is central.

## `sources/bpf-next/drivers/watchdog/gxp-wdt.c`
- Purpose: HPE GXP watchdog driver using a child device created by the timer driver, with register base passed through `platform_data`.
- Key symbols/config: count/control offsets `0x10/0x16`, tick conversion macros using `100` ticks per second, `MASK_WDGCS_ENABLE/RELOAD`, max heartbeat `655350 ms`.
- Dependencies/integration: no DT/MMIO resource mapping here; probe trusts `dev->platform_data` as base address from parent timer driver; registers watchdog ops including restart and timeleft.
- Risks/study notes: `set_timeout()` clamps written hardware count to `max_hw_heartbeat_ms / 10` but still stores requested `wdd->timeout`, so core auto-ping may be needed for longer logical timeouts; no `watchdog_init_timeout()` means runtime configuration comes only from defaults or userspace changes.

## `sources/bpf-next/drivers/watchdog/hpwdt.c`
- Purpose: HPE iLO2+ PCI watchdog driver with optional NMI-based pretimeout handling, crash-kernel transition behavior, and direct MMIO timer programming.
- Key symbols/config: params `soft_margin`/`timeout`, `nowayout`, `pretimeout`, `kdumptimeout`; MMIO offsets `0x6e/0x70/0x72`; `SECS_TO_TICKS()` conversion, fixed pretimeout `9s`, NMI handler `hpwdt_pretimeout()` when enabled.
- Dependencies/integration: PCI driver over specific iLO devices, optional `CONFIG_HPWDT_NMI_DECODING`; probe maps BAR1, inspects whether timer is already running, registers watchdog core device with restart-like behavior handled by hardware/NMI rather than explicit restart op.
- Risks/study notes: global register pointers make this effectively single-instance; pretimeout is rounded/forced to 9 seconds; kdump mode can disable or extend watchdog during panic path; NMI path mutates watchdog state very late, so this file is tightly coupled to crash/reboot sequencing.

## `sources/bpf-next/drivers/watchdog/i6300esb.c`
- Purpose: Intel 6300ESB PCI watchdog driver using memory-mapped timer/reload registers plus PCI config bits for enable/lock behavior.
- Key symbols/config: `struct esb_dev`, heartbeat range `1..2046s`, unlock sequence `0x80` then `0x86`, two-stage timers `TIMER1`/`TIMER2`, `ESB_WDT_LOCK` implements nowayout at hardware level.
- Dependencies/integration: PCI BAR0 MMIO plus PCI config registers `ESB_CONFIG_REG` and `ESB_LOCK_REG`; probe initializes hardware, clears boot timeout flag, programs timers, and registers a watchdog device.
- Risks/study notes: start/stop rely on PCI config writes outside MMIO timer block; timeout math shifts seconds by 9 to match 1 kHz-ish decrement semantics; `stop()` returns nonzero if disable failed, unlike many drivers that return 0 unconditionally.

## `sources/bpf-next/drivers/watchdog/iTCO_wdt.c`
- Purpose: Intel TCO watchdog platform driver covering multiple ICH/PCH generations, including NO_REBOOT bit management, I/O-resource TCO programming, and suspend-to-idle handling.
- Key symbols/config: `struct iTCO_wdt_private`, module params `heartbeat`, `nowayout`, `turn_SMI_watchdog_clear_off`; version-aware helpers `seconds_to_ticks()` / `ticks_to_seconds()`, multiple `update_no_reboot_bit_*()` implementations, and `iTCO_wdt_no_reboot_bit_setup()`.
- Dependencies/integration: relies on platform data from chipset glue (`itco_wdt_platform_data`), TCO/SMI I/O resources, and sometimes MMIO GCS/PMC or Intel PMC APIs; registers a watchdog core device and preserves running-state detection from `TCO1_CNT`.
- Risks/study notes: hardware semantics vary materially by TCO version, especially timeout units and NO_REBOOT storage; probe force-clears status bits and may disable SMI-based watchdog clearing; suspend only stops watchdog for suspend-to-idle style cases, reflecting ACPI-specific timekeeping constraints.

## `sources/bpf-next/drivers/watchdog/ib700wdt.c`
- Purpose: Legacy IB700 SBC watchdog misc-device driver using two fixed I/O ports for start and stop control.
- Key symbols/config: params `timeout`, `nowayout`; `ibwdt_ping()` maps timeout seconds into a 4-bit hardware level via `15 - ((timeout + 1) / 2)`; close magic `'V'` controls whether stop is allowed.
- Dependencies/integration: synthetic platform device plus platform driver probe that merely claims I/O regions and registers `/dev/watchdog`; no watchdog-core integration.
- Risks/study notes: timeout granularity is coarse and limited to `0..30s`; driver keeps global singleton state and open flag; start is implicit on open/write, and shutdown handler always disables the watchdog.

## `sources/bpf-next/drivers/watchdog/ibmasr.c`
- Purpose: IBM Automatic Server Restart driver for several IBM server platforms, exposing a misc watchdog interface and handling several board-specific ASR register layouts.
- Key symbols/config: DMI-based board detection into `ASMTYPE_*`, platform-specific base/read/write addresses and toggle/disable masks, helpers `asr_toggle()`, `asr_enable()`, `asr_disable()`, module param `nowayout`.
- Dependencies/integration: no watchdog core; init uses DMI strings to choose hardware type, then reserves fixed I/O region and registers `/dev/watchdog`.
- Risks/study notes: timeout is fixed in hardware (`WDIOC_GETTIMEOUT` always returns 256); hardware access model varies significantly between TOPAZ/JASPER/PEARL/JUNIPER/SPRUCE; the driver is entirely global-state based and assumes a single ASR device.
