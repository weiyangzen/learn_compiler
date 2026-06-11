## `sources/bpf-next/drivers/misc/cardreader/rts5261.c`
- Purpose: Realtek RTS5261 PCIe card-reader chip-specific backend. It fills `struct pcr_ops`, initializes chip policy, manages SD power/voltage/clocking, ASPM/L1off, and over-current protection for the generic `rtsx_pcr` core.
- Important symbols/config:
  - `rts5261_pcr_ops` wires chip hooks such as `card_power_on`, `switch_output_voltage`, `force_power_down`, `process_ocp`, `set_aspm`.
  - `rts5261_init_from_hw()` reads efuse + PCI config registers (`PCR_SETTING_REG*`) to derive `pcr->aspm_en`, `sd30_drive_sel_*`, `rtd3_en`, reverse-socket flag, and MMC capability.
  - `rts5261_pci_switch_clock()` is the chip-specific SSC/divider algorithm; it differs from generic code in divider math and initial clock behavior for newer IC versions.
  - `rts5261_init_params()` establishes defaults: SDR50/SDR104/SD Express capability, phases, LTR defaults, OCP thresholds, and hook table.
- Dependencies/integration:
  - Depends heavily on generic helpers from `linux/rtsx_pci.h` and `rtsx_pcr.c`: register/PHY access, command queueing, ASPM/LTR policy.
  - Uses register definitions/macros from `rts5261.h` and generic card-reader macros from platform headers.
  - Selected from `rtsx_pcr_init_chip()` by PCI device ID `0x5261`.
- Risks:
  - Many register writes ignore return codes; failure paths are partial except for some PHY writes and command sends.
  - `drive_sel` indexes fixed `[4][3]` tables with no local bounds check; validity depends on vendor settings parsing.
  - Power/efuse init contains chip-version and vendor-setting branches that are hard to validate without datasheet.
- Study notes: Read together with `rtsx_pcr.c` for lifecycle order, and with `rts5261.h` to decode the magic register constants.

## `sources/bpf-next/drivers/misc/cardreader/rts5261.h`
- Purpose: RTS5261 register map and vendor-setting decode macros.
- Important symbols/config:
  - Vendor-setting extractors: `rts5261_vendor_setting_valid`, `rts5261_reg_to_aspm`, `rts5261_reg_to_sd30_drive_sel_*`, `rts5261_reg_to_rtd3`, `rts5261_reg_check_mmc_support`.
  - Power/voltage/OCP registers: `RTS5261_LDO1233318_POW_CTL`, `RTS5261_DV3318_CFG`, `RTS5261_LDO1_CFG*`, `RTS5261_REG_PME_FORCE_CTL`.
  - SSC depth encodings for chip-specific clock switching.
  - Public entry point: `rts5261_pci_switch_clock()`.
- Dependencies/integration:
  - Consumed primarily by `rts5261.c`; also referenced by generic init code in `rtsx_pcr.c` for some shared register names.
- Risks:
  - Macro decode logic is ABI-critical; bitfield mistakes here would silently corrupt board policy.
  - Several constants overlap generic names like `FORCE_PM_CONTROL`; namespace is local but easy to misuse across chips.
- Study notes: Useful as the authoritative key for understanding the opaque config-register parsing in `rts5261_init_from_hw()`.

## `sources/bpf-next/drivers/misc/cardreader/rts5264.c`
- Purpose: Realtek RTS5264 PCIe card-reader chip backend. Similar role to RTS5261 but with extra OCP/OVP domains, more complex efuse setup, and some revision-specific behavior.
- Important symbols/config:
  - `rts5264_pcr_ops` populates chip hooks including `optimize_phy`.
  - `rts5264_init_from_hw()` contains the most chip-specific logic: efuse length/validity handling, IC version B special register programming, reverse CD/WP handling, and persistence of vendor settings to shadow registers/config space.
  - `rts5264_process_ocp()` monitors three fault sources: SD/SDVIO OCP, VDD3 OCP, and OVP.
  - `rts5264_pci_switch_clock()` uses a variant SSC sequence with IC-version-specific `BIG_KVCO` handling.
- Dependencies/integration:
  - Uses `rts5264.h` register definitions plus generic `rtsx_pcr` helpers.
  - Bound through `rtsx_pcr_init_chip()` for PCI device ID `0x5264`.
- Risks:
  - Significant revision-specific magic writes (`0xFF14`..`0xFF33`, config `0x718`) are opaque and difficult to audit.
  - OCP init/config is broader than RTS5261 and touches multiple rails; bad tuning could cut power aggressively or miss faults.
  - As in RTS5261, many write calls do not check errors.
- Study notes: Compare against `rts5261.c` to isolate what is generic card-reader policy versus 5264-only board/power quirks.

## `sources/bpf-next/drivers/misc/cardreader/rts5264.h`
- Purpose: RTS5264 register definitions, revision constants, and vendor-setting decode macros.
- Important symbols/config:
  - Decode macros: `rts5264_reg_to_aspm`, `rts5264_reg_check_reverse_socket`, `rts5264_reg_check_wp_reverse`, `rts5264_reg_to_rtd3`.
  - Fault-monitoring register set: `RTS5264_OCP_VDD3_*`, `RTS5264_OVP_*`, `RTS5264_LDO[123]_CFG*`.
  - Revision IDs: `RTS5264_IC_VER_A/B/C`.
  - Public clock API: `rts5264_pci_switch_clock()`.
- Dependencies/integration:
  - Used by `rts5264.c` and generic init/interrupt logic in `rtsx_pcr.c` for status bits like SD Express link-fail clearing.
- Risks:
  - Fault/threshold constants directly encode hardware current/voltage behavior; readers should not assume semantic parity with RTS5261.
- Study notes: The header explains why RTS5264 code handles extra reverse-CD/WP and OVP cases absent in RTS5261.

## `sources/bpf-next/drivers/misc/cardreader/rtsx_pcr.c`
- Purpose: Generic Realtek PCIe card-reader core driver. Handles PCI probe/remove, DMA/command engines, interrupt flow, power management, child MFD registration, and dispatch to chip-specific ops.
- Important symbols/config:
  - `rtsx_pci_ids[]` declares supported PCI IDs and drives chip selection.
  - Low-level transport APIs exported to subdrivers: `rtsx_pci_write_register`, `rtsx_pci_read_register`, PHY accessors, command queue/send, DMA SG transfer, PPBUF helpers, pull-control helpers.
  - `rtsx_pci_switch_clock()` is generic but dispatches to `rts5261_pci_switch_clock`, `rts5228_pci_switch_clock`, or `rts5264_pci_switch_clock` when needed.
  - Lifecycle: `rtsx_pci_probe()` allocates BAR mapping/coherent buffers/IRQ, then `rtsx_pci_init_chip()` selects per-chip params and `rtsx_pci_init_hw()` performs hardware bring-up.
  - PM paths: system suspend/resume plus runtime idle/suspend/resume coordinate power-down and reinit.
- Dependencies/integration:
  - Depends on chip init functions declared in `rtsx_pcr.h` and headers for specific chips (`rts5261.h`, `rts5264.h`, etc.).
  - Registers `mfd_cell` child device(s), notably SD/MMC.
  - Exports many symbols for sibling modules and child drivers.
- Risks:
  - Concurrency is nontrivial: IRQ handler, workqueue, completions, runtime PM, and spinlock/mutex domains overlap.
  - Command/DMA completions collapse several error modes into generic codes; hardware failure diagnosis depends on debug logs.
  - Chip-specific conditionals are spread across generic code (`PID_5261`, `PID_5264`, etc.), so behavior is not fully encapsulated in ops tables.
- Study notes: This is the control-plane hub. Read `rtsx_pcr_init_chip()`, `rtsx_pci_init_hw()`, `rtsx_pci_isr()`, and runtime PM functions first.

## `sources/bpf-next/drivers/misc/cardreader/rtsx_pcr.h`
- Purpose: Shared declarations/macros for the Realtek PCIe card-reader family.
- Important symbols/config:
  - Clocking constants: `MIN_DIV_N_PCR`, `MAX_DIV_N_PCR`, `SSC_CLOCK_STABLE_WAIT`.
  - Default LTR timings and assorted chip-specific efuse/PM register constants used by multiple implementations.
  - Vendor-setting decode helpers for older/generic chips and `map_sd_drive()`.
  - Prototypes for all `*_init_params()` functions and generic OCP/LTR/OOBS helpers.
- Dependencies/integration:
  - Included by chip backends and the generic PCR core.
- Risks:
  - Mixed generic and chip-local macros make this header a dense dependency surface; accidental reuse across chip families is easy.
- Study notes: Use it as the cross-family glossary when reading `rtsx_pcr.c` and chip-specific backends.

## `sources/bpf-next/drivers/misc/cardreader/rtsx_usb.c`
- Purpose: Realtek USB card-reader core. Implements USB transport, command protocol, clock switching, chip reset/init, autosuspend policy, and MFD child registration for SD/MS functions.
- Important symbols/config:
  - Module param `polling_pipe` selects card-status polling via control pipe or bulk path.
  - Transport helpers: `rtsx_usb_transfer_data`, `rtsx_usb_send_cmd`, `rtsx_usb_get_rsp`, register read/write helpers, PPBUF accessors.
  - `rtsx_usb_switch_clock()` is the USB analogue of PCR clock programming.
  - `rtsx_usb_reset_chip()` programs baseline card-reader registers and OCP/non-crystal mode behavior.
  - `rtsx_usb_probe()` allocates buffers, initializes chip, sets up SG timeout timer, and registers MFD children.
- Dependencies/integration:
  - Uses `linux/rtsx_usb.h` protocol definitions and exposes symbols to child drivers.
  - Integrates with USB PM/autosuspend and child-device wake/resume.
- Risks:
  - Several control/bulk transactions allocate tiny temporary buffers with per-call heap usage.
  - Timeout/cancel behavior for USB SG is custom; races depend on timer vs completion ordering.
  - Autosuspend policy checks live card presence and ongoing operations, so power bugs are possible under contention.
- Study notes: The command protocol is simpler than PCR but still layered: command buffer construction, send, optional response fetch.

## `sources/bpf-next/drivers/misc/cb710/Kconfig`
- Purpose: Kconfig for ENE CB710/720 flash card-reader support.
- Important symbols/config:
  - `CB710_CORE` enables the core PCI driver/module `cb710`.
  - `CB710_DEBUG` adds `DEBUG` compile flag and verbose logs.
  - `CB710_DEBUG_ASSUMPTIONS` is an internal bool defaulting `y`, used for extra sanity checks.
- Dependencies/integration:
  - Depends on `PCI`; downstream flash-card format drivers must be enabled separately.
- Risks:
  - Debug-assumption code can introduce `BUG_ON` behavior in development builds.
- Study notes: Small config surface; most behavior differences are debug-only.

## `sources/bpf-next/drivers/misc/cb710/Makefile`
- Purpose: Build rules for the CB710 driver.
- Important symbols/config:
  - `ccflags-$(CONFIG_CB710_DEBUG) := -DDEBUG`
  - `cb710-y := core.o sgbuf2.o`
  - `cb710-$(CONFIG_CB710_DEBUG) += debug.o`
- Dependencies/integration:
  - Produces module/object `cb710.o`.
- Risks:
  - None beyond debug build variation.
- Study notes: Confirms `debug.c` is compiled only with `CONFIG_CB710_DEBUG`.

## `sources/bpf-next/drivers/misc/cb710/core.c`
- Purpose: Core PCI driver for ENE CB710/720 multi-slot flash reader. Configures PCI registers, allocates per-slot platform devices, routes IRQs, and manages suspend/resume.
- Important symbols/config:
  - `cb710_pci_configure()` performs “magic writes” derived from Windows driver behavior.
  - `cb710_register_slot()` creates platform devices (`cb710-mmc`, `cb710-ms`, `cb710-sm`) backed by per-slot I/O offsets.
  - `cb710_irq_handler()` iterates slot handlers under `irq_lock`.
  - `cb710_probe()` detects active slot types from PCI config register `0x48`, maps BAR0, requests IRQ, allocates platform ID from `ida`, and registers slot devices.
- Dependencies/integration:
  - Depends on `linux/cb710.h` abstractions (`cb710_chip`, `cb710_slot`, slot masks, helper macros).
  - Presents each card slot as a child platform device for format-specific drivers.
- Risks:
  - Hardware enablement relies on undocumented config-register programming.
  - Slot registration/unregistration uses memory-ordering barriers and debug-only refcounts; correctness depends on subtle ordering around `irq_handler`.
  - Suspend simply frees IRQ; resume re-requests it, with minimal hardware reinit.
- Study notes: This is a classic bridge/core driver; the child-slot abstraction is the main architectural point.

## `sources/bpf-next/drivers/misc/cb710/debug.c`
- Purpose: Optional register-dump utilities for CB710.
- Important symbols/config:
  - Macro-generated readers/dumpers for 8/16/32-bit register views.
  - `allow[]` masks which register bytes are safe/meaningful to read.
  - `cb710_dump_regs()` chooses dump width(s) and block selection.
- Dependencies/integration:
  - Built only with `CONFIG_CB710_DEBUG`; exported `cb710_dump_regs` can be called by sibling code.
- Risks:
  - Debug output assumes the allow-mask is accurate; reading disallowed registers is intentionally avoided.
- Study notes: Useful for reverse engineering register layout; not part of normal runtime.

## `sources/bpf-next/drivers/misc/cb710/sgbuf2.c`
- Purpose: Scatter-gather iterator helpers that read/write 32-bit words across potentially unaligned SG segments for CB710 users.
- Important symbols/config:
  - `cb710_sg_dwiter_read_next_block()` returns the next dword, padding with zeros past buffer end.
  - `cb710_sg_dwiter_write_next_block()` writes the next dword, discarding bytes beyond buffer end.
  - Internal helpers handle alignment-sensitive fast path vs copy-based slow path.
- Dependencies/integration:
  - Uses `sg_mapping_iter`; exported for other CB710 slot drivers.
- Risks:
  - Correctness depends on `miter->consumed` handling and SG iterator contract.
  - `sg_dwiter_write_slow()` writes via `memcpy(miter->addr, ...)`; readers should verify that this is intended despite not adding `consumed` to destination base.
- Study notes: Good target for careful review if CB710 data corruption appears.

## `sources/bpf-next/drivers/misc/cs5535-mfgpt.c`
- Purpose: Platform driver exposing AMD Geode CS5535/CS5536 multi-function general-purpose timers.
- Important symbols/config:
  - Module param `mfgptfix` controls timer reset workaround mode (`0`, undocumented MSR reset `1`, soft reset `2`).
  - Exported timer API: `cs5535_mfgpt_alloc_timer`, `free_timer`, `read`, `write`, `toggle_event`, `set_irq`.
  - `scan_timers()` inspects `MFGPT_REG_SETUP` to mark available timers.
- Dependencies/integration:
  - Uses MSRs (`rdmsr/wrmsr`), I/O ports, and a singleton `cs5535_mfgpt_chip`.
  - Intended as shared infrastructure for other Geode drivers.
- Risks:
  - Global singleton design means no per-device isolation.
  - Reset mode `1` explicitly uses undocumented hardware behavior.
  - `soft_reset()` constructs temporary timers without initializing `.chip`, but only calls event-toggle paths that do not dereference it.
- Study notes: The exported API is the main contract; probe only sets up shared state and discovers free timers.

## `sources/bpf-next/drivers/misc/ds1682.c`
- Purpose: I2C driver for Dallas DS1682 elapsed time recorder; exposes counters and EEPROM through sysfs and nvmem.
- Important symbols/config:
  - Register constants for config/alarm/elapsed/event counter/EEPROM.
  - `ds1682_show` / `ds1682_store` back generic sysfs attributes `elapsed_time`, `alarm_time`, `event_count`.
  - `ds1682_eeprom_attr` exposes raw 10-byte EEPROM via binary sysfs file.
  - `ds1682_nvmem_read/write` register nvmem access to same EEPROM area.
- Dependencies/integration:
  - Requires `I2C_FUNC_SMBUS_I2C_BLOCK`.
  - Integrates with hwmon-style sensor attributes and nvmem subsystem.
- Risks:
  - Elapsed-time reads retry only five times against rollover; still assumes stable monotonic behavior.
  - Driver intentionally omits write-protect enable/disable support to avoid irreversible writes.
  - Sysfs and nvmem expose overlapping writable EEPROM access paths.
- Study notes: Simple driver; most semantics are in sysfs attribute scaling between quarter-seconds and milliseconds.

## `sources/bpf-next/drivers/misc/dummy-irq.c`
- Purpose: Minimal debugging module that registers a shared handler on a user-specified IRQ and logs the first observed interrupt.
- Important symbols/config:
  - Module parameter `irq` via `module_param_hw`.
  - `dummy_interrupt()` prints once and returns `IRQ_NONE`.
  - `dummy_irq_init/exit` request/free the IRQ.
- Dependencies/integration:
  - Standalone debug aid; no child devices or subsystem registration beyond IRQ.
- Risks:
  - Returning `IRQ_NONE` is deliberate for spurious IRQ debugging but unsuitable for real handling.
  - Only first interrupt is logged due to static `count`.
- Study notes: Pure instrumentation module.

## `sources/bpf-next/drivers/misc/dw-xdata-pcie.c`
- Purpose: PCI misc driver for Synopsys DesignWare xData PCIe traffic generator/performance monitor.
- Important symbols/config:
  - Register layout `struct dw_xdata_regs` mirrors device MMIO block.
  - Sysfs controls `read` and `write`: writing boolean starts/stops traffic, reading reports measured MB/s.
  - `dw_xdata_start()` configures continuous burst mode with `CONTROL_*` bits; `dw_xdata_perf()` samples counters over 100 ms.
  - `dw_xdata_pcie_probe()` enables BAR0, sizes max RD/WR length from PCIe MPS/readrq, programs target endpoint memory address (`BAR0 + 0x8000000`), and registers a misc device.
- Dependencies/integration:
  - Uses PCI core and miscdevice/sysfs; matched on Synopsys vendor/device ID.
- Risks:
  - Rate reporting uses `jiffies` timestamps and hardware counters, so precision is limited by HZ and counter semantics.
  - Continuous traffic is stopped by clearing `BURST_REPEAT`; no broader teardown/reset exists.
  - Device naming/IDA parsing on remove depends on `misc_dev.name` format.
- Study notes: Control plane is intentionally small; hardware semantics are mostly encoded in control-bit macros.

## `sources/bpf-next/drivers/misc/eeprom/Kconfig`
- Purpose: Kconfig menu for miscellaneous EEPROM drivers.
- Important symbols/config:
  - Defines selectable drivers such as `EEPROM_AT24`, `EEPROM_AT25`, `EEPROM_93CX6`, `EEPROM_93XX46`, `EEPROM_EE1004`, `EEPROM_M24LR`, etc.
  - Many options select `NVMEM`/`NVMEM_SYSFS`, `REGMAP`, or `SPI_MEM` automatically.
  - Help text captures important configuration constraints, especially for `AT24` chip sizing/addressing.
- Dependencies/integration:
  - Organizes per-bus driver selection under one menu.
- Risks:
  - Misconfiguration warnings in help text are operationally important, especially for `AT24`.
- Study notes: Useful to understand which drivers expose nvmem and which remain legacy sysfs-centric.

## `sources/bpf-next/drivers/misc/eeprom/Makefile`
- Purpose: Build map for EEPROM-related misc drivers.
- Important symbols/config:
  - One `obj-$(CONFIG_...) += ...` line per driver, including `at24.o`, `at25.o`, `ee1004.o`, `eeprom_93cx6.o`, etc.
- Dependencies/integration:
  - Mirrors the Kconfig options one-to-one.
- Risks:
  - None; purely build wiring.
- Study notes: Confirms module file names produced by each Kconfig option.

## `sources/bpf-next/drivers/misc/eeprom/at24.c`
- Purpose: Main generic I2C EEPROM/FRAM/ROM driver for a wide range of AT24-like devices, exposed through nvmem.
- Important symbols/config:
  - `struct at24_data` tracks addressing mode, page size, offsets, per-bank regmaps, regulator, and optional read post-processing.
  - Chip tables (`AT24_CHIP_DATA*`, `at24_ids`, OF/ACPI matches) define byte length, flags, special behaviors like serial/MAC address regions and VAIO redaction.
  - Read/write path: `at24_read`/`at24_write` use runtime PM, mutex protection, `regmap_bulk_read/write`, and address translation across multi-address chips.
  - Probe logic interprets firmware properties: `pagesize`, `address-width`, `size`, `num-addresses`, `read-only`, `no-read-rollover`, `label`.
- Dependencies/integration:
  - Built on I2C, regmap, regulator, runtime PM, and nvmem.
  - Creates dummy I2C clients/regmaps for additional bank addresses.
  - SPD variant may instantiate a `jc42` temperature sensor.
- Risks:
  - Configuration errors are explicitly dangerous: wrong size/address-width/page size can corrupt data.
  - Multi-address translation and `AT24_FLAG_NO_RDROL` behavior are subtle and hardware-specific.
  - Probe does a live test read only when ACPI power state is D0; behavior differs for powered-off devices.
- Study notes: This file is mostly policy around a small core: address translation, bounded I/O chunking, and firmware-derived chip description.

## `sources/bpf-next/drivers/misc/eeprom/at25.c`
- Purpose: Generic SPI EEPROM/FRAM driver using the `spi-mem` API, exported through nvmem plus optional sysfs for FRAM serial/JEDEC ID.
- Important symbols/config:
  - `struct at25_data` carries SPI EEPROM description, address length, nvmem config, optional FRAM serial and ID caches.
  - Read/write engine: `at25_ee_read`, `at25_ee_write`, `at25_wait_ready`; writes page-chunk and poll `AT25_RDSR`.
  - Firmware parsing: `at25_fw_to_chip()` for AT25 EEPROM properties, `at25_fram_to_chip()` for Cypress FRAM autodetection via `FM25_RDID`/`FM25_RDSN`.
  - Sysfs attrs `sernum` and `jedec_id` are exposed through `at25_groups`.
- Dependencies/integration:
  - Uses `spi_mem_exec_op`, `spi_mem_adjust_op_size`, and nvmem.
  - Matched by OF compatible or SPI device IDs.
- Risks:
  - Addressing mode and `EE_INSTR_BIT3_IS_ADDR` handling are critical for larger chips.
  - FRAM ID parsing has multiple vendor-format branches and byte-order quirks.
  - Writes assume status polling semantics compatible with supported parts.
- Study notes: The probe path splits cleanly between EEPROM property-driven configuration and FRAM identification-driven configuration.

## `sources/bpf-next/drivers/misc/eeprom/digsy_mtc_eeprom.c`
- Purpose: Board-specific helper that instantiates a GPIO-bitbanged SPI bus and a `eeprom-93xx46` device for DigsyMTC display configuration EEPROMs.
- Important symbols/config:
  - Hard-coded GPIO numbers for CLK/CS/DI/DO/OE.
  - `gpiod_lookup_table`, `software_node` with `"data-size" = 8`, and static `spi_board_info`.
  - `digsy_mtc_eeprom_devices_init()` installs lookup table, board info, software node, and registers `spi_gpio` platform device at initcall time.
- Dependencies/integration:
  - Depends on `GPIO_MPC5200`, `SPI_GPIO`, and the 93xx46 EEPROM driver.
- Risks:
  - Source comment already calls out the design problem: static GPIO grabbing instead of proper DT-described devices.
  - Fixed GPIO numbers and bus ID make it highly board-specific and fragile.
- Study notes: This is compatibility glue, not a reusable EEPROM core.

## `sources/bpf-next/drivers/misc/eeprom/ee1004.c`
- Purpose: Driver for DDR4 SPD EEPROMs following JEDEC EE1004, which use page-select sideband I2C addresses.
- Important symbols/config:
  - Global `ee1004_bus_lock` and `ee1004_bus_data[]` serialize page selection per adapter.
  - `ee1004_set_current_page()` selects page 0/1 via dummy clients at `0x36/0x37`, with fallback verification on NACK.
  - `ee1004_read()` exposes the 512-byte EEPROM through nvmem, chunked by page and SMBus block size.
  - Probe may also instantiate a `jc42` temperature sensor based on SPD contents.
- Dependencies/integration:
  - Uses SMBus byte and block operations; registers extra dummy I2C clients per bus.
  - Registers read-only nvmem device.
- Risks:
  - Shared per-bus page state means all accesses must remain serialized; the global lock is correctness-critical.
  - Static `EE1004_MAX_BUSSES` limit of 8 is a hard scalability cap.
  - Page-select devices are tracked out-of-band from the main client.
- Study notes: The page-switch protocol is the key special case; everything else is straightforward read-only nvmem wrapping.

## `sources/bpf-next/drivers/misc/eeprom/eeprom_93cx6.c`
- Purpose: Bit-banged helper library for Microwire EEPROMs 93c46/93c66, exposing read/write primitives to other drivers.
- Important symbols/config:
  - Core bus sequencing helpers: `eeprom_93cx6_startup`, `cleanup`, pulse helpers, `write_bits`, `read_bits`.
  - Exported APIs: `eeprom_93cx6_read`, `multiread`, `readb`, `multireadb`, `wren`, `write`.
  - Uses function pointers in `struct eeprom_93cx6` for register I/O and quirk handling (`has_quirk_extra_read_cycle`).
- Dependencies/integration:
  - Consumers provide the low-level signal wiring in `struct eeprom_93cx6`; this file is generic protocol logic.
- Risks:
  - Timing is implemented with `ndelay`/`usleep_range`; correctness depends on caller-provided register access semantics.
  - Write completion polling is timeout-based and logs via `printk` on failure.
- Study notes: This is reusable protocol code, not a standalone driver; read it together with a concrete consumer to see signal mapping.
