## `sources/bpf-next/drivers/watchdog/msc313e_wdt.c`
Platform watchdog driver for MStar MSC313e using MMIO registers `REG_WDT_CLR`, `REG_WDT_MAX_PRD_{L,H}` and an input clock to convert seconds into hardware ticks. It integrates with the watchdog core via `watchdog_ops`, OF match `"mstar,msc313e-wdt"`, suspend/resume hooks, and `devm_watchdog_register_device()`. Main risk is lifecycle handling in `msc313e_wdt_settimeout()`: it rewrites timeout by calling `start()` again, which re-enables the clock without an explicit stop path first; also note the probe’s comma-expression assignments are valid but easy to misread.

## `sources/bpf-next/drivers/watchdog/mt7621_wdt.c`
Mediatek/Ralink MT7621 watchdog driver using timer registers plus a syscon/regmap reset-status source (`SYSC_RSTSTAT`, `WDT_RST_CAUSE`) and optional reset-control deassert. Core symbols are the `TMR1CTL_*` bits, `mt7621_wdt_set_timeout()` programming milliseconds into `TIMER_REG_TMR1LOAD`, and running-state detection through `TIMER_REG_TMR1CTL`. Integration is straightforward platform/DT watchdog-core registration, but `RALINK_WDT_TIMEOUT` is unused and probe initializes timeout with `watchdog_init_timeout(..., max_timeout, ...)`, so the effective default appears to become max timeout rather than the nominal 30 seconds.

## `sources/bpf-next/drivers/watchdog/mtk_wdt.c`
Full-featured Mediatek watchdog plus reset-controller driver: it handles watchdog start/stop/restart, pretimeout IRQ delivery, SoC-specific reset-controller sizing from DT bindings, and exposes software reset lines through `reset_controller_dev`. Important pieces are `WDT_MODE`, `WDT_LENGTH`, `WDT_SWSYSRST{,_EN}`, the `mtk_wdt_data` SoC table, and `toprgu_reset_*()` spinlock-protected reset control. Risks/study notes: pretimeout is not arbitrary, it is effectively half the timeout; DT booleans `mediatek,disable-extrst` and `mediatek,reset-by-toprgu` are read only after initial watchdog init/register paths; and the file mixes watchdog and reset-controller responsibilities, so review both subsystems together.

## `sources/bpf-next/drivers/watchdog/mtx-1_wdt.c`
Legacy miscdevice `/dev/watchdog` driver for an MTX-1 GPIO-toggled watchdog, built around a global singleton, a software timer, and a decrementing `ticks` counter. Key behavior lives in `mtx1_wdt_trigger()` toggling `gpiod`, `mtx1_wdt_start()/stop()`, and the old ioctl/write interface rather than watchdog core registration. Main risks are the singleton/global design, lack of modern watchdog-core integration, and the explicit `FIXME` in remove about queue-state locking.

## `sources/bpf-next/drivers/watchdog/nct6694_wdt.c`
Nuvoton NCT6694 watchdog driver implemented as an MFD child speaking a USB-backed command protocol through `nct6694_write_msg()`/`nct6694_read_msg()`. Important symbols are the packed message formats (`nct6694_wdt_setup`, `nct6694_wdt_cmd`), per-device timeout/pretimeout module-param arrays, and IDA-assigned `wdev_idx` selecting one of up to two watchdog channels. Risks: `timeout < pretimeout` handling prints the reversed warning text (`"pretimeout < timeout"`), `get_timeleft()` collapses read failures to `0`, and command payloads use literal four-byte opcodes (`"WDTC"`, `"WDTS"`) that are protocol-critical.

## `sources/bpf-next/drivers/watchdog/ni903x_wdt.c`
ACPI-based National Instruments watchdog using raw I/O ports discovered by walking `_CRS`, then programming seed/counter/control bytes directly. Core logic is `ni903x_wdd_set_timeout()` converting seconds to a 24-bit counter with `NIWD_PERIOD_NS`, `ni903x_start()`/`ni903x_wdd_ping()`, and `ni903x_wdd_get_timeleft()` using the capture-counter bit before reading three counter bytes. Integration is old-style platform + ACPI + explicit register/unregister, with the main study point being its low-level I/O-resource parsing and bytewise hardware interface.

## `sources/bpf-next/drivers/watchdog/nic7018_wdt.c`
National Instruments NIC7018 watchdog driver over I/O ports, using an unlock register, coarse timeout quantization, and a watchdog-core interface. The interesting part is `nic7018_get_config()`: requested seconds are mapped onto one of two hardware periods/dividers, then `nic7018_timeout()` computes the actual effective timeout that is written back to `wdd->timeout`. Risk is semantic mismatch between requested and actual timeout due to quantization; consumers must treat returned timeout as authoritative.

## `sources/bpf-next/drivers/watchdog/npcm_wdt.c`
Nuvoton NPCM watchdog driver with discrete timeout buckets encoded into `NPCM_WTCR` and an interrupt path that reports pretimeout events via `watchdog_notify_pretimeout()`. Important details are the timeout-to-register mapping in `npcm_wdt_start()/set_timeout()`, restart support, optional clock acquisition, and detection of a running watchdog via `NPCM_WTE`. Risks: `clk_prepare_enable()` return values are ignored in start/restart, the driver always enables `NPCM_WTIE` even though the public watchdog capabilities do not advertise configurable pretimeout, and probe makes the IRQ mandatory.

## `sources/bpf-next/drivers/watchdog/nv_tco.c`
Legacy NVIDIA TCO watchdog driver that wraps PCI hardware scanning inside a synthetic platform device/driver, then exposes `/dev/watchdog` via miscdevice operations. Hardware programming revolves around `nv_tco.h` macros, `seconds_to_ticks()`, `tco_timer_set_heartbeat()`, and chipset setup in `nv_tco_getdevice()` that disables TCO SMI and flips the reboot-enabling SMBUS bit. Risks/study notes: it is old pre-watchdog-core code, globally singleton, depends on manual PCI enumeration rather than a real pci_driver, and timeout granularity is constrained by 0.6-second ticks and the 6-bit TCO timer field.

## `sources/bpf-next/drivers/watchdog/nv_tco.h`
Header defining NV TCO register offsets/macros (`TCO_RLD`, `TCO_TMR`, `TCO_STS`, `TCO_CNT`) plus chipset-specific SMBUS/SMI control bits needed by `nv_tco.c`. Integration role is purely ABI/layout description for port I/O and PCI config manipulation. Study note: the status comments explain why the driver trusts `TCO2TO_STS` instead of `BOOT_STS`, which clarifies reboot-cause handling in the C file.

## `sources/bpf-next/drivers/watchdog/octeon-wdt-main.c`
Complex Cavium Octeon watchdog implementation that maintains one hardware watchdog per CPU, layers software countdown periods over a short hardware max interval, and routes late-stage failures into NMI register dumps. Key mechanisms are per-CPU `per_cpu_countdown[]`, IRQ poke handler `octeon_wdt_poke_irq()`, CPU hotplug setup, boot-vector/NMI integration, and `octeon_wdt_calc_parameters()` deriving a divisible period from the requested heartbeat. Main risks are architectural coupling to Octeon CSR/NMI machinery, many global state variables, and the fact that `start()/stop()` toggle countdown policy while hardware watchdogs are generally armed during module init/CPU online.

## `sources/bpf-next/drivers/watchdog/octeon-wdt-nmi.S`
MIPS assembly stage-2 NMI handler that reconfigures CVMSEG, saves all GPRs into CVMSEG, zeroes the scratch area for erratum handling, sets up a stack, and tail-calls `octeon_wdt_nmi_stage3()` in C. Its integration role is to preserve machine state in a watchdog-triggered NMI path where normal kernel stack/state cannot be trusted. Study note: the infinite loop after returning is intentional; if stage 3 returns, recovery is no longer attempted.

## `sources/bpf-next/drivers/watchdog/of_xilinx_wdt.c`
Xilinx timebase watchdog driver for OF platforms, with a fixed hardware-configured timeout derived from `xlnx,wdt-interval` and either a common-clock source or `clock-frequency`. Important parts are the two enable bits split across `TWCSR0/1`, `xwdt_selftest()` checking that the timebase register advances, and `xlnx,wdt-enable-once` being mapped to `nowayout`. Risk is that timeout is not runtime-adjustable despite watchdog-core registration; configuration is effectively DT- and hardware-defined.

## `sources/bpf-next/drivers/watchdog/omap_wdt.c`
TI OMAP watchdog-core driver with runtime PM, explicit posted-write polling, enable/disable magic sequences through `SPR`, and optional reset-cause reporting from platform data. Important functions are `omap_wdt_reload()`, `omap_wdt_enable()/disable()`, `omap_wdt_set_timer()`, and the PM-aware `start/stop/ping/set_timeout` methods guarded by a mutex. Notable risk: `early_enable` triggers `omap_wdt_start()` before registration and then again after registration, so the early-start path is duplicated and worth checking carefully.

## `sources/bpf-next/drivers/watchdog/omap_wdt.h`
Register and conversion macro header for the OMAP watchdog: register offsets, timeout bounds, prescaler constant `PTV`, and conversion helpers `GET_WLDR_VAL()` / `GET_WCCR_SECS()`. Its integration role is to encode the 32 KHz up-counter model consumed by `omap_wdt.c`. Study note: the header makes clear that the driver uses a load-value inversion scheme rather than programming seconds directly.

## `sources/bpf-next/drivers/watchdog/orion_wdt.c`
Marvell Orion/Armada watchdog driver with several SoC-specific clocking/start-stop quirks, optional pretimeout IRQs, and DT compatibility fallback logic for legacy register layouts. Core abstractions are `struct orion_watchdog_data`, SoC-specific `clock_init/start/stop/enabled` hooks, and resource handling for the main timer, reset-out register, and optional reset-out-mask register. Risks: `orion_wdt_info.options` is mutable global state and gets `WDIOF_PRETIMEOUT` ORed at probe time, and the driver advertises `WDIOF_SETTIMEOUT` but provides no `.set_timeout` op.

## `sources/bpf-next/drivers/watchdog/pc87413_wdt.c`
Legacy Super-I/O watchdog driver that directly sequences configuration registers to route the watchdog pin, enable SWC, select bank 3, and program timeout in minutes. Most logic is old miscdevice/open-write-ioctl flow, with helper steps (`pc87413_select_wdt_out()`, `pc87413_enable_swc()`, `pc87413_programm_wdto()`) mirroring hardware programming documentation. Risk: `WDIOC_SETTIMEOUT` truncates seconds to minutes with integer division, so sub-minute values become `0` and are not rejected.

## `sources/bpf-next/drivers/watchdog/pcwd.c`
ISA Berkshire PC Watchdog driver with legacy miscdevice interfaces for `/dev/watchdog` and optional `/dev/temperature`, plus an internal kernel timer that periodically re-pings the hardware. Important areas are ISA command mode handling (`send_isa_command()`, `set_command_mode()`), revision A vs C differences, boot-status/temperature support, and heartbeat sourcing from DIP switches when the module parameter is `0`. Clear bug/risk: `WDIOC_SETOPTIONS` on revision C performs enable/disable work but still unconditionally returns `-EINVAL`.

## `sources/bpf-next/drivers/watchdog/pcwd_pci.c`
PCI Berkshire watchdog variant using raw I/O ports, command/response transactions (`send_command()`), reboot notifier shutdown, and optional temperature reporting. Key symbols are the card command set (`CMD_*`), status bits `WD_PCI_*`, heartbeat programming with 16-bit seconds, and `pcipcwd_get_timeleft()` reading remaining timeout from the board. Integration is an old pci_driver + miscdevice design; risks are singleton/global assumptions and weak validation of command success in some helper paths like timeout programming.

## `sources/bpf-next/drivers/watchdog/pcwd_usb.c`
USB HID-based Berkshire watchdog driver that keeps an interrupt URB alive for asynchronous responses and issues commands via HID `SET_REPORT` control transfers. Important mechanisms are `usb_pcwd_send_command()`, the shared `usb_pcwd_private` command-response state filled by `usb_pcwd_intr_done()`, reboot-notifier shutdown, and separate miscdevices for watchdog and temperature. Risks: global singleton `usb_pcwd_device`, busy-wait polling with `mdelay()`, and disconnect/open races that are only partially contained by `disconnect_mutex` and the per-device mutex.

## `sources/bpf-next/drivers/watchdog/pic32-dmt.c`
Microchip PIC32 Deadman Timer driver using direct register access plus PIC32-specific `SET/CLR` register aliases from platform data headers. Core flow is `dmt_keepalive()`’s two-key windowed clear sequence, timeout discovery from `DMTPSCNT_REG` and the input clock, and boot-status detection by temporarily mapping the reset block and clearing `RESETCON_DMT_TIMEOUT`. Main risk is the file-global `pic32_dmt_wdd`: multiple device instances would share one watchdog_device structure.

## `sources/bpf-next/drivers/watchdog/pic32-wdt.c`
PIC32 watchdog driver for the standard WDT block, deriving timeout from postscaler and clock source fields in `WDTCON`, rejecting windowed-clear mode, and clearing reset cause through the reset controller region. Important helpers are `pic32_wdt_get_post_scaler()`, `pic32_wdt_get_timeout_secs()`, and `pic32_wdt_keepalive()` which writes the halfword clear key. As with `pic32-dmt.c`, the static global `pic32_wdd` makes this effectively singleton at the source level.

## `sources/bpf-next/drivers/watchdog/pika_wdt.c`
PIKA FPGA watchdog implemented as a miscdevice plus a software timer that keeps reloading a very short hardware watchdog by writing the FPGA reset-control register. Key pieces are `pikawdt_reset()` enabling/programming the watchdog in the FPGA, `pikawdt_ping()` doing periodic in-kernel keepalive, and bootstatus extraction from a second FPGA-mapped POST register area. Major risk: `pikawdt_release()` appears semantically inverted, deleting the internal ping timer only on unexpected close (`!expect_close`) and leaving it running after a magic close.

## `sources/bpf-next/drivers/watchdog/pm8916_wdt.c`
Qualcomm PM8916 PMIC watchdog as a child of the PON block, using a regmap inherited from the PMIC MFD and a base address read from the parent’s `reg` property. Important state is the split S1/S2 timer model (`RESET_S1_TIMER`, `RESET_S2_TIMER`), optional bark IRQ support for pretimeout, and bootstatus synthesis from `POFF_REASON1/2`. Risk: `pm8916_wdt_configure_timers()` writes `timeout - pretimeout` with no explicit validation that pretimeout is not larger than timeout.

## `sources/bpf-next/drivers/watchdog/pnx4008_wdt.c`
NXP PNX4008 watchdog driver with restart-handler support and direct timer/match/reset register programming on a fixed 13 MHz watchdog clock. The start path resets the counter, arms internal/external reset outputs, configures pulse width, and writes `MATCH0 = timeout * WDOG_COUNTER_RATE`; restart can choose “soft” vs “hard” semantics based on the reboot command string’s first character. Risks: the driver advertises `WDIOF_KEEPALIVEPING` but does not implement `.ping`, and it uses file-global `wdt_base`/`pnx4008_wdd`, so instance-safety is limited.

## `sources/bpf-next/drivers/watchdog/pretimeout_noop.c`
Very small pretimeout governor module registering governor name `"noop"` and logging an alert on pretimeout via `pretimeout_noop()`. Its integration role is purely with the watchdog governor framework in `watchdog_pretimeout.h`. Risk/study note: `MODULE_DESCRIPTION` says “Panic watchdog pretimeout governor”, which does not match the actual no-op/logging behavior.

## `sources/bpf-next/drivers/watchdog/pretimeout_panic.c`
Pretimeout governor module registering `"panic"` and deliberately calling `panic("watchdog pretimeout event\n")` when selected. Integration is limited to governor registration/unregistration. Study note: this file is the strict counterpart to `pretimeout_noop.c`; the behavior is minimal and intentionally terminal.

## `sources/bpf-next/drivers/watchdog/pseries-wdt.c`
POWER pSeries watchdog driver backed by the hypervisor `H_WATCHDOG` hypercall, with module parameters selecting timeout and expiration action (poweroff, hard restart, dump+restart). Important details are the hypercall flag encoding (`PSERIES_WDTF_OP_*`, `PSERIES_WDTF_ACTION_*`), capability query via `PSERIES_WDTQ_*`, and the assumption that watchdog number `1` is used. Risk: `watchdog_info` advertises `WDIOF_PRETIMEOUT`, but the driver exposes no pretimeout programming or notification support in its ops.

## `sources/bpf-next/drivers/watchdog/qcom-wdt.c`
Qualcomm watchdog-core driver for multiple register layouts (`apcs_tmr`, `kpss`) with optional bark IRQ pretimeout support and restart support that forces a fast bite. Important symbols are the layout tables, `struct qcom_wdt_match_data`, `qcom_wdt_start()` programming bark/bite ticks from the clock rate, and `cpu-offset` DT handling to select CPU0’s timer block. Main risk is lack of validation for `pretimeout <= timeout`: `bark = timeout - pretimeout` can underflow and program a huge bark interval.
