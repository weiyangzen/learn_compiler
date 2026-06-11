## `sources/bpf-next/drivers/pnp/resource.c`
Purpose: core PnP resource/option management for legacy IRQ/DMA/IO/MEM resources. It builds `pnp_option` entries (`pnp_register_*_resource()`), owns current resource lists (`pnp_add_*_resource()`, `pnp_get_resource()`), validates candidate allocations (`pnp_check_*()`), and parses boot-time reserve knobs via `__setup("pnp_reserve_*=")`.

Important symbols/config: global reserve arrays `pnp_reserve_irq/dma/io/mem`; helpers `pnp_build_option()`, `pnp_new_resource()`, `pnp_resource_type()`, `pnp_possible_config()`, `pnp_range_reserved()`. `CONFIG_PCI` adds ISA IRQ penalization and PCI legacy-IDE IRQ conflict detection; `CONFIG_ISA_DMA_API` gates DMA validation.

Dependencies/integration: uses kernel resource claim APIs (`request_region`, `request_mem_region`, `request_irq`, `request_dma`), PnP device iteration (`pnp_for_each_dev`), PCI/libata helpers, and per-device `dev->options` / `dev->resources` lists.

Risks/study notes: validation is intentionally legacy-biased and hard-codes IRQ 0-15 and DMA 0-7 rules; `cannot_compare()` ignores disabled resources, but `pnp_range_reserved()` does not skip them; `pnp_possible_config()` only accepts exact start/size or bitmap membership, not wider range reasoning.

## `sources/bpf-next/drivers/pnp/support.c`
Purpose: utility/debug layer for PnP protocol drivers.

Important symbols: `pnp_is_active()` infers activeness from first port/mem/irq/dma slots; `pnp_eisa_id_to_string()` decodes compressed EISA IDs; `pnp_resource_type_name()`, `pnp_option_priority_name()`, `dbg_pnp_show_resources()`, and `dbg_pnp_show_option()` format internal state.

Dependencies/integration: depends on `pnp_resource_type()` from `resource.c`, PnP accessors/macros from `<linux/pnp.h>`, and debug logging via `pnp_dbg()`.

Risks/study notes: comment already flags `pnp_is_active()` as unreliable because `pnp_disable_dev()` only clears auto-assigned resources; EISA decode keeps a historical 6-bit first-character quirk for compatibility, so it is not a strict spec implementation.

## `sources/bpf-next/drivers/pnp/system.c`
Purpose: PnP “system resource” driver that reserves motherboard/firmware-described resources so later allocators do not reuse them.

Important symbols/config: matches `PNP0c02` and `PNP0c01`; `reserve_resources_of_dev()` filters disabled/invalid ranges and ignores low IO ports `< 0x100`; driver flag `PNP_DRIVER_RES_DO_NOT_CHANGE` makes it reservation-only. `fs_initcall(pnp_system_init)` places registration after PCI BAR claiming but before resource assignment for uninitialized PCI devices.

Dependencies/integration: uses `pnp_get_resource()` from the PnP core and kernel resource reservation APIs. `reserve_range()` allocates a small `"pnp %s"` name string and reserves IO or MEM accordingly.

Risks/study notes: reservation failures are treated as mostly harmless because other subsystems may already reserve the same ranges; successful reservations clear `IORESOURCE_BUSY` on the returned resource, which is subtle and worth checking against wider resource-tree expectations.

## `sources/bpf-next/drivers/power/Kconfig`
Purpose: top-level power-driver menu fanout.

Important symbols/config: simply `source`s `drivers/power/reset/Kconfig`, `drivers/power/sequencing/Kconfig`, and `drivers/power/supply/Kconfig`.

Dependencies/integration: this is the entry point that makes reset, sequencing, and supply driver menus visible in Kconfig.

Risks/study notes: no logic here beyond menu composition.

## `sources/bpf-next/drivers/power/Makefile`
Purpose: top-level build routing for power drivers.

Important symbols/config: `obj-$(CONFIG_POWER_RESET) += reset/`, `obj-$(CONFIG_POWER_SEQUENCING) += sequencing/`, `obj-$(CONFIG_POWER_SUPPLY) += supply/`.

Dependencies/integration: ties the Kconfig booleans/tristates to subdirectory builds.

Risks/study notes: no local logic; it shows reset and sequencing are independently selectable.

## `sources/bpf-next/drivers/power/reset/Kconfig`
Purpose: configuration surface for board/SoC reset, power-off, and reboot-mode drivers.

Important symbols/config: `menuconfig POWER_RESET` gates the whole subtree; most entries are arch- or MFD-specific. Hidden/shared pieces include `REBOOT_MODE`, `SYSCON_REBOOT_MODE`, and `NVMEM_REBOOT_MODE`, which support reboot-reason/mode infrastructure rather than direct reset only.

Dependencies/integration: options select required frameworks (`MFD_SYSCON`, `REGMAP_I2C`, `REBOOT_MODE`, etc.) and bind drivers to OF, PCI, I2C, ACPI, or platform-specific subsystems.

Risks/study notes: defaults can auto-enable handlers on some SoCs; multiple drivers may compete for the same restart/poweroff role, so priorities and legacy `pm_power_off` usage matter.

## `sources/bpf-next/drivers/power/reset/Makefile`
Purpose: object mapping for reset/poweroff drivers.

Important symbols/config: one `obj-$(CONFIG_...) += file.o` per driver; `obj-$(CONFIG_REBOOT_MODE) += reboot-mode.o` makes the reboot-mode core shared by `syscon-reboot-mode.o` and `nvmem-reboot-mode.o`.

Dependencies/integration: directly mirrors `reset/Kconfig`.

Risks/study notes: useful as an index of which drivers are legacy one-offs versus shared infrastructure users.

## `sources/bpf-next/drivers/power/reset/arm-versatile-reboot.c`
Purpose: restart handler for ARM Integrator/Versatile/RealView families via syscon registers.

Important symbols/config: `enum versatile_reboot` selects machine-specific sequences from OF match data; `versatile_reboot()` writes unlock values and reset patterns to different offsets; `versatile_reboot_nb.priority = 192` makes it high-priority. Probe is `device_initcall()` and binds from compatible strings only.

Dependencies/integration: relies on `syscon_node_to_regmap()`, OF match data, restart-handler registration, and memory barrier `dsb()` after programming reset.

Risks/study notes: global `syscon_regmap` and `versatile_reboot_type` assume one active instance; no capability probing beyond compatible match, so studying the exact register sequences per board family matters.

## `sources/bpf-next/drivers/power/reset/as3722-poweroff.c`
Purpose: AS3722 PMIC-based power-off handler.

Important symbols/config: `as3722_pm_power_off()` sets `AS3722_POWER_OFF` in `AS3722_RESET_CONTROL_REG`; probe only registers if the parent DT node advertises `ams,system-power-controller`.

Dependencies/integration: depends on parent MFD driver data (`struct as3722 *`) and the modern `devm_register_sys_off_handler(..., SYS_OFF_MODE_POWER_OFF, ...)` path.

Risks/study notes: returns success/no-op when the DT property is absent, so the driver can bind without becoming the platform power controller; no restart support is present.

## `sources/bpf-next/drivers/power/reset/at91-poweroff.c`
Purpose: legacy AT91 shutdown-controller poweroff driver using global `pm_power_off`.

Important symbols/config: static `at91_shdwc` stores mapped shutdown and optional DDR controller bases plus slow clock; `at91_poweroff()` is ARM assembly that optionally powers down LPDDR2/3 then writes `AT91_SHDW_KEY | AT91_SHDW_SHDW`; DT properties configure wakeup mode/counter/RTC/RTT bits in `AT91_SHDW_MR`.

Dependencies/integration: uses platform MMIO mapping, slow clock enable, compatible-node lookup for `atmel,sama5d3-ddramc`, and old global `pm_power_off`.

Risks/study notes: global state means only one instance can own shutdown; DDR handling only keeps the mapping if controller type is LPDDR2/3; failure paths correctly disable the clock, but the shutdown path itself is architecture-specific inline assembly.

## `sources/bpf-next/drivers/power/reset/at91-reset.c`
Purpose: AT91/SAMA5/SAMA7 restart driver plus optional per-device reset-controller support and power-on-reason sysfs.

Important symbols/config: `struct at91_reset` holds restart controller, RAM controllers, optional device-reset register block, notifier, and match-data-driven `reset_args`; `at91_reset()` assembly disables SDRAM access, powers RAM down, then writes `AT91_RSTC_CR`; `at91_rcdev_init()` exposes reset lines for SoCs like `sama7g5`; `power_on_reason` sysfs reports decoded reset cause.

Dependencies/integration: restart handler registration, reset-controller framework, DT match data, slow clock, `power_on_reason` string constants, and RAMC compatibles.

Risks/study notes: behavior changes by compatible, including a special `sam9x60` mode-register write; sysfs file creation happens after handler registration, so partial init is possible if that step fails; RAM-controller discovery is global DT scanning, not local child lookup.

## `sources/bpf-next/drivers/power/reset/at91-sama5d2_shdwc.c`
Purpose: newer AT91-compatible shutdown-controller driver with richer wake-input and debouncer configuration.

Important symbols/config: `struct reg_config` abstracts bit positions across `sama5d2`, `sam9x60`, and `sama7g5`; DT properties `debounce-delay-us`, `atmel,wakeup-rtc-timer`, `atmel,wakeup-rtt-timer`, and per-child `reg` / `atmel,wakeup-active-high` shape `AT91_SHDW_MR` and `AT91_SHDW_WUIR`; `at91_poweroff()` also switches master clock to slow clock before shutdown.

Dependencies/integration: uses PMIC/PMC/DDRC headers, OF child traversal, global `pm_power_off`, and probe-time lookup of PMC/DDRAMC nodes by compatible.

Risks/study notes: singleton `at91_shdwc` is enforced with `-EBUSY`; manual `iounmap()` and global pointers mean lifecycle is more delicate than devm-only drivers; wake-source reporting is limited to the configured bit layout.

## `sources/bpf-next/drivers/power/reset/atc260x-poweroff.c`
Purpose: power-off and restart support for Actions Semi ATC2603C/ATC2609A PMICs.

Important symbols/config: per-chip `*_do_poweroff()` routines set wakeup-source bits, select S3 vs deep sleep, then trigger restart or shutdown; `*_init()` programs default wake sources at probe; both SYS_OFF power-off and restart handlers are registered.

Dependencies/integration: depends on parent MFD `regmap`, power-supply status via `power_supply_is_system_supplied()`, and sys_off handlers.

Risks/study notes: chip-specific logic is duplicated rather than table-driven; final `ret` from probe is the second registration result, so an earlier registration failure can be logged then overwritten.

## `sources/bpf-next/drivers/power/reset/axxia-reset.c`
Purpose: restart handler for LSI Axxia SoCs.

Important symbols/config: handler writes access key, selects internal boot source, marks efuse read done, and asserts chip reset through syscon offsets `SC_*`. Probe registers a restart sys_off handler with priority 128.

Dependencies/integration: DT supplies a `"syscon"` phandle; implementation is pure regmap writes.

Risks/study notes: no readback or delay verifies reset took effect; it is restart-only.

## `sources/bpf-next/drivers/power/reset/brcm-kona-reset.c`
Purpose: Broadcom Kona soft-reset driver.

Important symbols/config: two registers at offsets 0 and 4; reset requires first unlocking write access with `RSTMGR_WR_PASSWORD` then writing `0` to the soft-reset register. Probe maps the MMIO block and registers restart only.

Dependencies/integration: platform/OF driver, sys_off handler, direct MMIO.

Risks/study notes: uses a global mapped base, so it assumes a single instance; no error handling once the handler runs.

## `sources/bpf-next/drivers/power/reset/brcmstb-reboot.c`
Purpose: Broadcom STB restart handler with per-process-node bit layouts.

Important symbols/config: DT match data picks `reset_bits_40nm` or `reset_bits_65nm`; probe gets a syscon regmap plus two register offsets from phandle args; handler writes `rst_src_en`, reads it back, writes `sw_mstr_rst`, then reads back again.

Dependencies/integration: syscon phandle-args lookup and restart sys_off registration.

Risks/study notes: globals (`regmap`, `rst_src_en`, `sw_mstr_rst`, `reset_masks`) make it effectively singleton; readbacks only detect bus errors, not semantic success.

## `sources/bpf-next/drivers/power/reset/ep93xx-restart.c`
Purpose: EP93xx restart via auxiliary bus wrapper around a syscon/regmap provider.

Important symbols/config: `struct ep93xx_restart` stores `ep93xx_regmap_adev *`; handler sets then clears `EP93XX_SYSCON_DEVCFG_SWRST`; restart is registered with notifier priority 128.

Dependencies/integration: auxiliary device name `soc_ep93xx.reset-ep93xx`, SoC-specific callback table in `ep93xx_regmap_adev`, and restart notifier chain.

Risks/study notes: the actual register access abstraction lives outside this file; if `update_bits` is absent, probe refuses to bind.

## `sources/bpf-next/drivers/power/reset/gemini-poweroff.c`
Purpose: Gemini power-management controller driver handling both the power button IRQ path and actual shutdown command.

Important symbols/config: probe validates controller ID `GEMINI_PWC_ID`, enables the controller so button presses route through Linux, clears stale IRQs, and installs an IRQ handler that calls `orderly_poweroff(true)` for RTC or power-button events. `gemini_poweroff()` writes `GEMINI_CTRL_SHUTDOWN`.

Dependencies/integration: MMIO, IRQ, OF compatible `cortina,gemini-power-controller`, and poweroff sys_off handler.

Risks/study notes: startup busy-waits until status clears; if hardware misbehaves, probe can spin; infrared-triggered events are explicitly ignored.

## `sources/bpf-next/drivers/power/reset/gpio-poweroff.c`
Purpose: generic GPIO pulse-based poweroff driver.

Important symbols/config: properties `input`, `active-delay-ms`, `inactive-delay-ms`, `timeout-ms`, and `priority`; handler drives active, inactive, active again and waits for shutdown before warning.

Dependencies/integration: gpiod consumer API, firmware properties, and SYS_OFF poweroff registration.

Risks/study notes: all timing uses `mdelay()`, so the handler is fully busy-waiting; `priority > 255` is rejected, but GPIO direction/value calls are otherwise assumed to succeed.

## `sources/bpf-next/drivers/power/reset/gpio-restart.c`
Purpose: generic GPIO pulse-based restart driver.

Important symbols/config: OF properties `open-source`, `priority`, `active-delay`, `inactive-delay`, `wait-delay`; handler emits active/inactive/active pulses and waits. Default priority is 129.

Dependencies/integration: gpiod, OF properties, SYS_OFF restart registration.

Risks/study notes: invalid `priority` only logs and falls back instead of failing; unlike the poweroff version, it uses `gpiod_set_value()` rather than the sleeping variant.

## `sources/bpf-next/drivers/power/reset/hisi-reboot.c`
Purpose: HiSilicon restart driver.

Important symbols/config: handler writes `0xdeadbeef` to a DT-specified `reboot-offset` within a mapped sysctrl block, then spins in `cpu_do_idle()` forever.

Dependencies/integration: OF MMIO mapping, restart notifier chain, ARM idle helper.

Risks/study notes: uses global `base` and `reboot_offset`; no unregister path or confirmation path exists, so if reset does not occur the CPU just idles indefinitely.

## `sources/bpf-next/drivers/power/reset/keystone-reset.c`
Purpose: TI Keystone restart driver with reset-type and watchdog-mux setup.

Important symbols/config: probe looks up two syscon regmaps/offsets, selects soft vs hard reset from `ti,soft-reset`, clears reset isolation, and programs watchdog reset muxes from `ti,wdt-list`; restart handler re-enables RSCTRL write access and clears the reset bit.

Dependencies/integration: syscon phandle-args, regmap, DT properties, restart sys_off registration.

Risks/study notes: probe performs persistent hardware configuration before any restart is requested; validation of `ti,wdt-list` is strict and can fail after earlier register programming.

## `sources/bpf-next/drivers/power/reset/linkstation-poweroff.c`
Purpose: Buffalo LinkStation / Netgear ReadyNAS power-off and restart shim built on Marvell PHY register hacks.

Important symbols/config: board match data selects MDIO node name and PHY programming style; reboot notifier forces the restart state, while `linkstation_poweroff()` clears that and then calls `kernel_restart("Power off")` so restart logic drives the PHY to power down.

Dependencies/integration: PHY page-selection helpers, MDIO bus lookup, global `pm_power_off`, reboot notifier.

Risks/study notes: very board-specific and depends on the first PHY on a named bus; there is a visible lifetime bug: the matched node is released with `of_node_put(dn)` before `of_match_node(ls_poweroff_of_match, dn)` is used.

## `sources/bpf-next/drivers/power/reset/ltc2952-poweroff.c`
Purpose: interface to an external LTC2952 PowerPath controller using GPIOs, IRQs, hrtimers, panic handling, and legacy `pm_power_off`.

Important symbols/config: `timer_trigger` delays orderly shutdown after trigger assertion; `timer_wde` toggles the watchdog GPIO to keep hardware alive during shutdown; `ltc2952_poweroff_kill()` asserts the kill GPIO on final poweroff. Optional `trigger-delay-ms` overrides the default 2.5s trigger timeout.

Dependencies/integration: gpiod, hrtimer, panic notifier chain, IRQ on trigger GPIO, and global `pm_power_off`.

Risks/study notes: global `ltc2952_data` is a transitional workaround noted in comments; mixing IRQ, timers, panic state, and global poweroff makes lifecycle subtle; `gpiod_to_irq(data->gpio_trigger)` is called even though the trigger GPIO is optional.

## `sources/bpf-next/drivers/power/reset/macsmc-reboot.c`
Purpose: Apple SMC-based reboot/poweroff implementation with NVMEM state tracking.

Important symbols/config: prepare handlers enter SMC atomic mode; final handlers write MBSE actions `off1` or `phra`; reboot notifier sends warning actions `offw`/`rest` and updates optional NVMEM cells like `shutdown_flag` and `boot_stage`. Probe also reads and clears `boot_error_count` / `panic_count`.

Dependencies/integration: Apple SMC MFD API, NVMEM consumer API, reboot notifier, and multiple SYS_OFF modes (`*_PREPARE`, final poweroff/restart).

Risks/study notes: behavior partly depends on optional firmware cells, so field behavior may vary by hardware/firmware; actual completion is not acknowledged beyond delay-and-warn fallback.

## `sources/bpf-next/drivers/power/reset/msm-poweroff.c`
Purpose: Qualcomm PS_HOLD drop driver reused for both restart and poweroff.

Important symbols/config: one mapped register `msm_ps_hold`; handler writes `0` then delays 10 seconds. Probe registers both restart and poweroff sys_off handlers.

Dependencies/integration: platform MMIO resource and sys_off framework.

Risks/study notes: probe ignores both `devm_register_sys_off_handler()` return values; restart and poweroff share the exact same mechanism, so platform firmware must distinguish outcomes.

## `sources/bpf-next/drivers/power/reset/mt6323-poweroff.c`
Purpose: poweroff via MediaTek PMIC RTC BBPU logic.

Important symbols/config: handler writes `RTC_BBPU_KEY`, triggers `RTC_WRTGR_MT6323`, then polls `RTC_BBPU_CBUSY` clear with `regmap_read_poll_timeout()`, delays 1s, and warns if still alive.

Dependencies/integration: parent `mt6397_chip->regmap`, MMIO resource supplying register base offset, and SYS_OFF poweroff registration.

Risks/study notes: only supports poweroff; individual `regmap_write()` calls before the poll are unchecked.

## `sources/bpf-next/drivers/power/reset/nvmem-reboot-mode.c`
Purpose: reboot-mode backend that stores the selected reboot magic in an NVMEM cell.

Important symbols/config: `nvmem_reboot_mode_write()` reads the cell once to determine storage width, rejects widths larger than `unsigned int`, then writes `magic` using that cell width; probe expects a cell named `"reboot-mode"`.

Dependencies/integration: `reboot-mode` core library and NVMEM consumer API.

Risks/study notes: the cell width determines how many bytes of `magic` are written, so DT/storage layout must match the intended encoding.

## `sources/bpf-next/drivers/power/reset/ocelot-reset.c`
Purpose: restart handler for Microsemi/Microchip switch SoCs.

Important symbols/config: match data selects syscon compatible, reset-protect register/bit, and optional serial-interface owner bit; handler clears vcore-protect, optionally forces boot SI ownership back to SIBM, then writes `SOFT_CHIP_RST`.

Dependencies/integration: reset register MMIO plus syscon regmap lookup by compatible string.

Risks/study notes: no error checks on the MMIO reset write; per-SoC boot-owner handling is encoded in static tables and is easy to misread without the hardware docs.

## `sources/bpf-next/drivers/power/reset/odroid-go-ultra-poweroff.c`
Purpose: board-specific power-off sequencing for Odroid Go Ultra’s dual-PMIC design.

Important symbols/config: `odroid_go_ultra_poweroff_prepare()` fetches RK817/RK818 regmaps and sets `DEV_OFF` on RK817 first, then RK818; module init only activates on root compatible `hardkernel,odroid-go-ultra` and creates a synthetic platform device.

Dependencies/integration: I2C device lookup by compatible, MFD regmaps from RK817/RK818, and `SYS_OFF_MODE_POWER_OFF_PREPARE` because register access may sleep.

Risks/study notes: global synthetic `pdev` and board-wide discovery make it singleton-style; it only provides the prepare phase, assuming the PMIC writes themselves finish the shutdown.

## `sources/bpf-next/drivers/power/reset/piix4-poweroff.c`
Purpose: Intel PIIX4 soft-off driver for systems like Malta using ACPI-style PM IO space plus a PCI special cycle.

Important symbols/config: global `pm_dev`/`io_offset`; handler clears `PMSTS_PWRBTN_STS`, programs `PMCNTRL` with S5 + `SUS_EN`, waits 10 ms, then issues `PIIX4_SUSPEND_MAGIC` as a PCI special cycle on device 1f.7. Probe binds PCI function `82371AB_3` and assigns `pm_power_off`.

Dependencies/integration: PCI resource request, legacy port IO, and global `pm_power_off`.

Risks/study notes: very chipset-specific and single-instance; success depends on exact southbridge behavior after the special cycle.

## `sources/bpf-next/drivers/power/reset/pwr-mlxbf.c`
Purpose: Mellanox BlueField power-button/reboot-button event driver.

Important symbols/config: ACPI HID `MLNXBF24` means reboot-button semantics, `MLNXBF29` means shutdown-button semantics; IRQ handler schedules a work item that emits a reboot netlink event or directly calls `orderly_poweroff(true)`.

Dependencies/integration: ACPI companion/HID, GPIO-to-IRQ from ACPI, workqueue helper `devm_work_autocancel()`.

Risks/study notes: this does not directly force reset/poweroff hardware; it feeds higher-level policy (netlink or orderly shutdown), so behavior depends on the rest of the system.

## `sources/bpf-next/drivers/power/reset/qcom-pon.c`
Purpose: Qualcomm PMIC PON driver for reboot-reason/mode storage and child population.

Important symbols/config: reboot-mode write updates `PON_SOFT_RB_SPARE` bits using a per-generation `reason_shift` from OF match data; compatibles distinguish Gen1/Gen2 layout or “no reason” mode. Probe also calls `devm_of_platform_populate()` for child devices.

Dependencies/integration: parent regmap from the PMIC MFD, reboot-mode core, and child platform population.

Risks/study notes: this is not the actual reboot/poweroff path; it only programs the reason bits. The writable bit range depends on the selected generation shift.

## `sources/bpf-next/drivers/power/reset/qemu-virt-ctrl.c`
Purpose: sys_off driver for QEMU’s `virt-ctrl` machine device.

Important symbols/config: writes `CMD_RESET` or `CMD_HALT` to `VIRT_CTRL_REG_CMD`; `virt_ctrl_write32()` is endian-aware. A reboot notifier also maps `SYS_HALT` to `CMD_HALT`.

Dependencies/integration: platform-device ID table, MMIO, sys_off handlers, and reboot notifier.

Risks/study notes: `VIRT_CTRL_REG_FEATURES` exists but is unused, so the driver assumes the command register semantics are always present.

## `sources/bpf-next/drivers/power/reset/qnap-poweroff.c`
Purpose: QNAP/Synology board poweroff via a UART command sent to a microcontroller.

Important symbols/config: match data supplies baud and one-byte command (`'A'` or `'1'`); handler reprograms UART1 divisor/LCR/IER/FCR/MCR and writes the poweroff command to TX. Probe maps the MMIO range, gets the UART clock, and claims global `pm_power_off`.

Dependencies/integration: serial register definitions, platform clock, OF compatible, and legacy `pm_power_off`.

Risks/study notes: hijacks UART1 unconditionally at shutdown; only one poweroff handler may own `pm_power_off`, and this driver explicitly refuses if one is already present.

## `sources/bpf-next/drivers/power/reset/reboot-mode.c`
Purpose: shared reboot-mode core library that maps reboot command strings to platform-specific magic values.

Important symbols/config: scans DT properties prefixed by `mode-`; `get_reboot_mode_magic()` also retries after replacing space/comma/slash with `-`; exposes the supported modes under `/sys/class/reboot-mode/<driver>/reboot_modes`; provides `reboot_mode_register()` and devm wrappers.

Dependencies/integration: reboot notifier chain, OF property iteration, custom class `reboot-mode`, and backend-provided `write()` callback.

Risks/study notes: `register_reboot_notifier()` is not checked for failure; device/sysfs state and mode tables are built separately, so lifetime and cleanup paths are worth tracing when adding new backends.

## `sources/bpf-next/drivers/power/reset/regulator-poweroff.c`
Purpose: low-priority generic poweroff by force-disabling a regulator.

Important symbols/config: probe gets a regulator named `"cpu"` and registers a low-priority `SYS_OFF_MODE_POWER_OFF`; handler uses `regulator_force_disable()`, waits 3s, and warns if power remains on.

Dependencies/integration: regulator consumer API and sys_off.

Risks/study notes: assumes cutting that regulator is safe and sufficient; low priority is intentional so it does not override more specific platform poweroff drivers.

## `sources/bpf-next/drivers/power/reset/restart-poweroff.c`
Purpose: fallback poweroff implementation for boards that can only restart and rely on boot firmware to hold the machine down.

Important symbols/config: handler sets global `reboot_mode = REBOOT_HARD` and calls `machine_restart(NULL)`; registered as low-priority poweroff.

Dependencies/integration: generic reboot path and sys_off framework.

Risks/study notes: this is not a true power-off path; the module author string is malformed (`<...ch"` missing `>`), which is harmless to runtime behavior but notable.

## `sources/bpf-next/drivers/power/reset/rmobile-reset.c`
Purpose: Renesas R-Mobile restart driver.

Important symbols/config: handler writes `RESCNT2_PRES` to reset-control register bank 2; probe maps platform resource index 1 and registers a high-priority restart sys_off handler.

Dependencies/integration: platform MMIO and OF compatible `renesas,sysc-rmobile`.

Risks/study notes: comment assumes some external HPB semaphore state is already correct; the driver itself does not acquire it.

## `sources/bpf-next/drivers/power/reset/sc27xx-poweroff.c`
Purpose: Spreadtrum/Unisoc SC27xx PMIC poweroff using legacy global hooks.

Important symbols/config: global parent `regmap`; `pm_power_off` writes `SC27XX_SLP_CTRL` and `SC27XX_PWR_PD_HW`; a `syscore` shutdown hook offlines other CPUs first so slow regmap/SPI access does not race on shutdown.

Dependencies/integration: CPU hotplug, syscore framework, parent PMIC regmap, and old `pm_power_off`.

Risks/study notes: global singleton with no remove/unregister path; shutdown correctness depends on CPU offlining working late in the reboot/poweroff sequence.

## `sources/bpf-next/drivers/power/reset/spacemit-p1-reboot.c`
Purpose: SpacemiT P1 PMIC poweroff/restart driver using newer convenience registration helpers.

Important symbols/config: handlers set `PWR_CTRL2_SHUTDOWN` or `PWR_CTRL2_RST` in PMIC register `PWR_CTRL2`; probe calls `devm_register_power_off_handler()` and `devm_register_restart_handler()`.

Dependencies/integration: parent regmap and platform-device ID table.

Risks/study notes: simple and modern, but it assumes those convenience helper APIs exist in the target kernel baseline.

## `sources/bpf-next/drivers/power/reset/st-poweroff.c`
Purpose: STMicroelectronics restart driver via syscfg registers.

Important symbols/config: static `reset_syscfg` table currently only covers STiH407 offsets/masks; handler clears reset and unmask bits through a global `st_restart_syscfg`; restart notifier priority is 192.

Dependencies/integration: syscon phandle `"st,syscfg"` and restart notifier chain.

Risks/study notes: global mutable pointer means only one active instance is expected; despite filename/comment wording, the implementation is restart-only.

## `sources/bpf-next/drivers/power/reset/syscon-poweroff.c`
Purpose: generic DT-driven poweroff through a syscon register update.

Important symbols/config: probe resolves regmap from a `"regmap"` phandle or parent syscon, reads `offset`, `value`, and optional `mask` with legacy compatibility, then registers a poweroff sys_off handler that calls `regmap_update_bits()`.

Dependencies/integration: syscon/regmap and OF properties.

Risks/study notes: old binding compatibility means `mask` may actually be interpreted as the value if `value` is absent; there is no post-write verification beyond a 1s delay and emergency log.

## `sources/bpf-next/drivers/power/reset/syscon-reboot-mode.c`
Purpose: syscon-backed reboot-mode storage driver.

Important symbols/config: probe gets parent regmap, `offset`, optional `mask` defaulting to all-ones, and registers a reboot-mode backend whose `write()` performs `regmap_update_bits()`.

Dependencies/integration: syscon parent, reboot-mode core, OF properties.

Risks/study notes: unlike `qcom-pon`, there is no built-in shifting or encoding layer; DT-provided magic values must already match the mask/bit placement.

## `sources/bpf-next/drivers/power/reset/syscon-reboot.c`
Purpose: generic syscon restart driver with optional per-reboot-mode encoding.

Important symbols/config: core handler chooses register/mask/value either from match-data `struct reboot_data` or from DT `offset`/`reg`, `value`, `mask`; current match-data specialization exists for `google,gs101-reboot`. Optional DT `priority` overrides the default 192.

Dependencies/integration: syscon/regmap, restart notifier chain, reboot-mode enums from the notifier `mode` argument.

Risks/study notes: without match data, all restart modes collapse to one catchall encoding; legacy `reg` and `offset` compatibility is supported, which can hide binding drift.

## `sources/bpf-next/drivers/power/reset/tdx-ec-poweroff.c`
Purpose: Toradex SMARC embedded-controller restart/poweroff driver over I2C.

Important symbols/config: strict `regmap_config` exposes only ID/version reads and volatile command register `EC_CMD_REG`; probe reads chip ID and firmware version, then registers firmware-priority sys_off handlers that send `EC_CMD_POWEROFF` or `EC_CMD_RESET`.

Dependencies/integration: I2C regmap, OF compatible `toradex,smarc-ec`, SYS_OFF priorities.

Risks/study notes: handlers only delay and warn after sending commands; there is no EC status polling, so completion is assumed.

## `sources/bpf-next/drivers/power/reset/th1520-aon-reboot.c`
Purpose: T-Head TH1520 restart/poweroff bridge to AON firmware RPC.

Important symbols/config: packed `th1520_aon_msg_empty_body` carries watchdog service/function IDs for poweroff or restart; probe registers both handlers at priority 200 and passes `adev->dev.platform_data` through as the RPC channel pointer.

Dependencies/integration: auxiliary bus, TH1520 AON firmware headers, and sys_off framework.

Risks/study notes: the platform-data contract is implicit and unchecked; `th1520_aon_call_rpc()` return status is ignored.

## `sources/bpf-next/drivers/power/reset/tps65086-restart.c`
Purpose: restart-only handler for the TPS65086 PMIC.

Important symbols/config: handler writes `TPS65086_FORCESHUTDN`, waits 200 ms, and warns if the system did not restart; probe gets parent `struct tps65086` and registers a high-priority restart sys_off handler.

Dependencies/integration: parent MFD/regmap and sys_off.

Risks/study notes: the restart path relies on board-level interpretation of the PMIC shutdown/reset behavior; there is no separate poweroff implementation here.

## `sources/bpf-next/drivers/power/reset/vexpress-poweroff.c`
Purpose: Versatile Express reset/poweroff support with shared global device selection.

Important symbols/config: OF compatibles distinguish shutdown, reset, and reboot functions; `vexpress_reset_do()` writes `0` to a VExpress config regmap and waits; restart uses a notifier, poweroff uses global `pm_power_off`, and an `active` sysfs attribute chooses which reset device is currently active.

Dependencies/integration: VExpress config regmap helper, reboot notifier chain, sysfs device attributes, and legacy `pm_power_off`.

Risks/study notes: multiple matched devices share global state (`vexpress_power_off_device`, `vexpress_restart_device`, refcounted notifier), so role selection is intentionally centralized and somewhat stateful.

## `sources/bpf-next/drivers/power/reset/xgene-reboot.c`
Purpose: APM X-Gene restart driver.

Important symbols/config: probe maps a CSR block and optional DT `mask` defaulting to all ones; handler writes that mask to the CSR, waits 1s, then logs failure if still alive.

Dependencies/integration: platform MMIO and restart sys_off registration.

Risks/study notes: restart only; the comment explicitly says shutdown is board-specific and should use another driver such as GPIO poweroff.

## `sources/bpf-next/drivers/power/sequencing/Kconfig`
Purpose: configuration menu for the new power-sequencing subsystem and providers.

Important symbols/config: `POWER_SEQUENCING` enables the framework; visible providers in this subset are `POWER_SEQUENCING_QCOM_WCN` and `POWER_SEQUENCING_PCIE_M2`, while `POWER_SEQUENCING_TH1520_GPU` is declared but its implementation is not shown here.

Dependencies/integration: options depend on OF, PCI, SERIAL_DEV_BUS, AUXILIARY_BUS, or `COMPILE_TEST`, reflecting that pwrseq is provider-driven.

Risks/study notes: the subsystem is separate from `drivers/power/reset`; it coordinates shared power-up sequences for consumers rather than final machine reset/poweroff.

## `sources/bpf-next/drivers/power/sequencing/Makefile`
Purpose: build glue for the power-sequencing framework and provider drivers.

Important symbols/config: `pwrseq-core.o` is built from `core.o` when `CONFIG_POWER_SEQUENCING=y/m`; provider objects are `pwrseq-qcom-wcn.o`, `pwrseq-thead-gpu.o`, and `pwrseq-pcie-m2.o`.

Dependencies/integration: mirrors the sequencing Kconfig symbols.

Risks/study notes: the Makefile references `pwrseq-thead-gpu.o`, but that source is outside the provided subset.

## `sources/bpf-next/drivers/power/sequencing/core.c`
Purpose: core 2024 power-sequencing framework that lets providers expose named targets built from reusable dependency-tracked “units,” and lets consumers request/match/power them.

Important symbols/config: private types `pwrseq_device`, `pwrseq_target`, `pwrseq_unit`, and `pwrseq_desc`; registration APIs `pwrseq_device_register()` / `devm_pwrseq_device_register()`; consumer APIs `pwrseq_get()`, `pwrseq_power_on()`, `pwrseq_power_off()`, `pwrseq_put()`. Dependency graphs are validated for cycles with `pwrseq_check_target_deps()` and a radix tree; runtime state uses per-unit `enable_count`, a device `state_lock`, a device `rw_lock`, and a global `pwrseq_sem` around the custom `pwrseq` bus.

Dependencies/integration: providers supply `match`, per-unit `enable/disable`, and per-target `post_enable`; consumers match against registered providers through the bus. `CONFIG_DEBUG_FS` adds a `pwrseq` debugfs dump of targets, units, dependency names, and enable counts.

Risks/study notes: most complexity is in reference counting and error unwinding when enabling/disabling nested dependencies; providers must make callbacks idempotent and sleep-safe. A good study path is: registration setup, matching path, `pwrseq_unit_enable()/disable()` recursion, then how `post_enable` is run after dropping `state_lock`.

## `sources/bpf-next/drivers/power/sequencing/pwrseq-pcie-m2.c`
Purpose: pwrseq provider for PCIe M.2 connectors, modeling shared regulators and optional `W_DISABLE_1#` / `W_DISABLE_2#` GPIOs as named targets such as `pcie` and `uart`.

Important symbols/config: connector-specific target tables for Key E and Key M; shared unit `pwrseq_pcie_m2_vregs_unit_data`; GPIO-backed units `pcie-enable` and `uart-enable`; `pwrseq_pcie_m2_match()` uses OF graph remote-endpoint parent matching to associate consumers with the connector. The Key E path also has a hardcoded 50 ms post-enable delay.

Dependencies/integration: regulators, GPIOs, OF graph, pwrseq core, and PCI bus notifiers. For Qualcomm WCN7850 PCI devices (`vendor == PCI_VENDOR_ID_QCOM`, `device == 0x1107`), the driver dynamically creates a serdev device plus a synthetic Bluetooth DT node using OF changesets.

Risks/study notes: the serdev/changeset hotplug path is the hardest part and deserves close tracing for add/remove cleanup. The 50 ms delay is explicitly marked as a workaround/FIXME, and the special-casing of WCN7850 means this provider currently embeds protocol-specific policy.

## `sources/bpf-next/drivers/power/sequencing/pwrseq-qcom-wcn.c`
Purpose: pwrseq provider for Qualcomm WCN/QCA PMU-controlled Bluetooth/WLAN modules.

Important symbols/config: per-family `pwrseq_qcom_wcn_pdata` encodes regulator names, delays, target tables, optional separate `vddio`, and custom match logic. Units model regulator enable, optional `vddio`, reference clock enable, XO clock assertion/deassertion, and BT/WLAN GPIOs; targets expose `"bluetooth"` and `"wlan"`, sometimes sharing the same final unit (`wcn3990`). Matching is based on DT supply properties such as `vddaon-supply`, `vddio-supply`, or `vdd-1.8-xo-supply`.

Dependencies/integration: regulators, GPIOs, optional clocks, OF matching, and the pwrseq core. Probe registers the provider after acquiring all rails and control lines.

Risks/study notes: one deliberate workaround keeps `wlan-enable` as `GPIOD_ASIS` instead of driving it low, because toggling it can drop the PCIe link; that means initial state may depend on firmware/bootloader. The per-chip sequencing tables are dense but the structure is regular: study `pdata`, then unit dependency arrays, then target `post_enable` timing for each hardware family.
