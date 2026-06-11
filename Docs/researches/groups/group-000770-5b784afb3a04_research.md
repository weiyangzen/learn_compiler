## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-pko.c`
- Purpose: executive-layer bring-up and teardown for Octeon PKO (packet output) hardware, including queue/port programming, enable/disable, shutdown, and rate limiting.
- Important symbols: `cvmx_pko_initialize_global`, `cvmx_pko_enable`, `cvmx_pko_disable`, `cvmx_pko_shutdown`, `cvmx_pko_config_port`, `cvmx_pko_rate_limit_packets`, `cvmx_pko_rate_limit_bits`; CN68XX has a separate path via `__cvmx_pko_port_map_o68` and `__cvmx_pko_queue_alloc_o68`.
- Dependencies/config: heavy CSR access via `cvmx_{read,write}_csr`, command-queue APIs (`cvmx_cmd_queue_initialize/buffer/shutdown`), helper topology APIs (`cvmx_helper_*`), FPA pool constants, and model gating with `OCTEON_IS_MODEL`.
- Integration role: bridges logical ports/queues to PKO hardware tables and command buffers; older chips use `cvmx_pko_config_port`, CN68XX mostly short-circuits that public API because setup is centralized elsewhere.
- Risks: many hard-coded model-specific mappings and QoS masks; queue init failures abort partially; static-priority validation is strict and pass1 silicon rejects static-priority mode; rate-limit math divides by caller-supplied rates with no local zero checks.
- Study notes: follow the hardware table programming sequence (`*_PTRS`, `REG_FLAGS`, queue mode) and note that shutdown explicitly invalidates all queue entries before resetting PKO.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-spi.c`
- Purpose: SPI4 interface startup/restart orchestration for supported Octeon parts, implemented as a callback-driven state machine.
- Important symbols: callback table `cvmx_spi_callbacks`; sequencing entry points `cvmx_spi_start_interface` and `cvmx_spi_restart_interface`; default stages `cvmx_spi_reset_cb`, `cvmx_spi_calendar_setup_cb`, `cvmx_spi_clock_detect_cb`, `cvmx_spi_training_cb`, `cvmx_spi_calendar_sync_cb`, `cvmx_spi_interface_up_cb`.
- Dependencies/config: only active on CN38XX/CN58XX; uses many SPI/STX/SRX/GMX CSR unions plus timing from `cvmx_sysinfo_get()->cpu_clock_hz`; `INVOKE_CB` aborts on first non-zero callback result.
- Integration role: centralizes low-level SPI link bring-up but allows board/platform code to replace individual phases through `cvmx_spi_set_callbacks`.
- Risks: long busy-wait polling and fixed delays dominate flow; timeouts are runtime-sensitive to `cpu_clock_hz`; restart intentionally skips calendar setup, so callers must preserve compatible calendar state.
- Study notes: the code assumes both Tx and Rx clocks exist even in half-duplex modes, and calendar tables are generated as simple round-robin port groups of four.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-sysinfo.c`
- Purpose: owns the single global `struct cvmx_sysinfo` instance exposed to the rest of the Octeon support code.
- Important symbols: static `sysinfo`; accessor `cvmx_sysinfo_get`.
- Dependencies/config: minimal; depends on `cvmx-sysinfo.h` layout and exports the accessor with `EXPORT_SYMBOL`.
- Integration role: all clock, board, DRAM, MAC, and bootloader-derived metadata in later files is funneled through this object.
- Risks: no initialization here; correctness depends entirely on early boot code populating `sysinfo` before consumers run.
- Study notes: this file is intentionally tiny; the real semantics live in writers such as `prom_init` in `setup.c`.

## `sources/bpf-next/arch/mips/cavium-octeon/executive/octeon-model.c`
- Purpose: decodes Octeon chip ID plus fuse state into a human-readable model string and feature bits.
- Important symbols: exported `__octeon_feature_bits`; fuse reader `cvmx_fuse_read_byte`; formatting helpers `octeon_model_get_string_buffer` and `octeon_model_get_string`.
- Dependencies/config: reads many fuse/CSR registers (`MIO_FUS_*`, `L2D_FUS3`, `MIO_FUS_PDF`), queries `cvmx_octeon_num_cores` and `octeon_get_clock_rate`, and uses `OCTEON_IS_MODEL` to resolve family-specific exceptions.
- Integration role: builds strings like `CN...p...-...-...` for system identification and sets crypto capability based on fuse state.
- Risks: large table/branch decoder with many family-specific exceptions; model naming can be overridden by fuse-programmed numbers/suffixes; static output buffer in `octeon_model_get_string` is not reentrant.
- Study notes: the decoding logic uses both core count and fuse-disable bits; pass numbering is inconsistent across families and is patched manually per family block.

## `sources/bpf-next/arch/mips/cavium-octeon/flash_setup.c`
- Purpose: platform driver that exposes bootbus flash as an MTD `map_info` device using bootbus region configuration read from hardware.
- Important symbols: serialized map accessors `octeon_flash_map_{read,write,copy_from,copy_to}`; probe `octeon_flash_probe`; DT match `compatible = "cfi-flash"`.
- Dependencies/config: relies on global `octeon_bootbus_sem`, bootbus CSR `CVMX_MIO_BOOT_REG_CFGX`, MTD map probing via `do_map_probe("cfi_probe", ...)`, and partition parsers `cmdlinepart` / optional `RedBoot`.
- Integration role: converts bootloader-configured flash chip-select geometry into a Linux physmap-like MTD device late in boot.
- Risks: assumes flash is arranged below `0x1fc00000`; only acts if region is enabled; no explicit unmap/remove path in this snippet; sizing is derived from aliasing convention rather than a DT size.
- Study notes: all flash accesses are semaphore-protected because bootbus is shared, and bank width is read directly from the hardware config register.

## `sources/bpf-next/arch/mips/cavium-octeon/oct_ilm.c`
- Purpose: debug module that measures interrupt latency using a CIU timer and exposes results through `debugfs`.
- Important symbols: `struct latency_info`, ISR `cvm_oct_ciu_timer_interrupt`, timer helpers `start_timer`/`disable_timer`, debugfs hooks `oct_ilm_show` and `reset_statistics`.
- Dependencies/config: uses timer `TIMER_NUM 3`, CIU timer CSRs, `read_c0_cvmcount`, `octeon_get_clock_rate`, `octeon_get_io_clock_rate`, and `debugfs`.
- Integration role: standalone diagnostics module, not core platform code; measures elapsed cycles between timer programming and interrupt arrival.
- Risks: global state `li` is unsynchronized between IRQ context and readers; average computation divides by `interrupt_cnt` without guarding the initial zero case; debugfs file modes appear write-only (`0222`) even for `statistics`.
- Study notes: measured latency uses `timer_start1 + cpu_interval`; `timer_start2` is collected but unused in reporting, so compare intent vs. implementation if extending it.

## `sources/bpf-next/arch/mips/cavium-octeon/octeon-crypto.c`
- Purpose: kernel-side save/restore wrapper for Octeon COP2 crypto state so kernel and userspace can safely share the hardware.
- Important symbols: `octeon_crypto_enable` and `octeon_crypto_disable`.
- Dependencies/config: COP2 helpers from `asm/cop2.h`, task stack status via `KSTK_STATUS(current)`, interrupt/preemption control, and per-task `thread.cp2` save area.
- Integration role: callers bracket hardware crypto operations with these helpers; enable returns prior CU2 ownership state encoded in `crypto_flags`.
- Risks: caller must always pair enable/disable; misuse can leave CU2 enabled or restore the wrong state; local IRQ disabling makes the critical section small but mandatory.
- Study notes: if the current task already owns CU2 in saved userspace state, kernel use steals it into `current->thread.cp2`; otherwise it snapshots the live kernel state into the caller-provided stack object.

## `sources/bpf-next/arch/mips/cavium-octeon/octeon-irq.c`
- Purpose: full Octeon interrupt-controller stack for CIU, CIU2, CIU3, GPIO-backed IRQs, mailbox IPIs, watchdog IRQs, chained CIB blocks, and MIPS core interrupt lines.
- Important symbols: per-controller init paths `octeon_irq_init_ciu`, `octeon_irq_init_ciu2`, `octeon_irq_init_ciu3`, `octeon_irq_init_gpio`, `octeon_irq_init_cib`; dispatchers `plat_irq_dispatch`, `octeon_irq_ip{2,3,4}_*`; exported `octeon_irq_get_block_domain`.
- Dependencies/config: deep use of Linux IRQ domain/chip infrastructure, SMP affinity APIs, DT parsing (`of_irq_init`, `irq_domain_*`), per-CPU mirror masks/spinlocks, and Octeon CSR blocks for CIU/CIU2/CIU3.
- Integration role: this is the central IRQ topology glue for Octeon SoCs, mapping hardware interrupt sources to Linux virqs and routing IP2/IP3/IP4 exceptions into the right controller backend.
- Risks: model-specific branches are extensive; affinity semantics differ between CIU versions; many paths assume one enabled target CPU at a time; bad DT descriptions or wrong line/bit mappings will silently break delivery.
- Study notes: pay attention to the split between legacy CIU mirror-register management and newer W1S/W1C lockless flows; CIU3 adds per-major-block domains and mailbox interrupt synthesis per local core.

## `sources/bpf-next/arch/mips/cavium-octeon/octeon-memcpy.S`
- Purpose: optimized Octeon/MIPS64 assembly for `memcpy`, `memmove`, `__raw_copy_from_user`, `__raw_copy_to_user`, and reverse copy helper `__rmemcpy`.
- Important symbols: exported `memcpy`, `memmove`, `__raw_copy_from_user`, `__raw_copy_to_user`; exception-table macro `EXC`; load/store exception labels `l_exc*` and `s_exc_p*u`.
- Dependencies/config: MIPS64 register/ABI headers, kernel exception table support, endianness-selected unaligned load/store sequences, and user-copy conventions from `uaccess`.
- Integration role: shared backend for normal kernel memory copies and fault-tolerant user copies on Octeon.
- Risks: extremely exception-path sensitive; comments define invariants around `AT`, `src`, and `dst` that must remain true for fault recovery; assembly assumes Octeon tolerates unaligned destination stores efficiently.
- Study notes: forward fast paths use large 16-word bursts plus prefetch; unaligned-source handling reconstructs aligned words with `ldl/ldr` or endian-swapped equivalents; `memmove` falls back to reverse byte copy when overlap requires it.

## `sources/bpf-next/arch/mips/cavium-octeon/octeon-platform.c`
- Purpose: platform-device publication and DT fixup layer for Octeon boards, including USB controller setup, RNG registration, and substantial runtime pruning/patching of built-in DTs.
- Important symbols: USB helpers `octeon2_usb_*`, EHCI/OHCI device init hooks, RNG init `octeon_rng_device_init`, DT mutators `octeon_fdt_set_phy`, `octeon_fdt_set_mac_addr`, `octeon_prune_device_tree`, `octeon_fill_mac_addresses`, and `octeon_publish_devices`.
- Dependencies/config: guarded heavily by `CONFIG_USB`; uses libfdt in-place editing, board detection via `cvmx_sysinfo_get()->board_type`, bootloader metadata via `octeon_bootinfo`, and helper-board PHY lookup APIs.
- Integration role: adapts generic/built-in DT descriptions to the actual board, bootbus layout, PHY wiring, MAC address inventory, USB clocking, CF/LED presence, and then populates platform devices from the edited tree.
- Risks: many board/model-specific hard-coded cases; in-place DT rewrites assume property sizes/layouts already match; USB clock startup is reference-counted globally and shared by EHCI/OHCI.
- Study notes: this file is the main bridge between bootloader-provided facts and Linux’s device model; read pruning logic together with `device_tree_init` in `setup.c`.

## `sources/bpf-next/arch/mips/cavium-octeon/octeon_boot.h`
- Purpose: bootloader ABI header for Octeon SMP/hotplug/kexec handoff structures and magic constants.
- Important symbols: `struct boot_init_vector`, `struct linux_app_boot_info`, `LABI_SIGNATURE`, `LABI_ADDR_IN_BOOTLOADER`, `AVAIL_COREMASK_OFFSET_IN_LINUX_APP_BOOT_BLOCK`, `BOOTLOADER_BOOT_VECTOR`.
- Dependencies/config: endian-conditional layout in `linux_app_boot_info`; used directly by `smp.c` and kexec/hotplug flows.
- Integration role: documents the fixed-memory protocol Linux uses to coordinate core startup/reset with the bootloader.
- Risks: structure layout is ABI-critical; offsets and addresses are hard-coded to bootloader conventions, so mismatches break hotplug/restart paths.
- Study notes: comments explicitly say this is a reduced copy of bootloader structures, which explains the offset macro for a specific field instead of a full shared definition.

## `sources/bpf-next/arch/mips/cavium-octeon/setup.c`
- Purpose: primary Octeon machine setup: boot info ingestion, sysinfo population, clock setup, memory discovery, restart/halt hooks, DT selection, CVMSEG/user I/O setup, kexec support, and early console wiring.
- Important symbols: `prom_init`, `plat_mem_setup`, `device_tree_init`, `octeon_user_io_init`, `octeon_restart`, `octeon_halt`, `octeon_get_clock_rate`, `octeon_get_io_clock_rate`, `prom_putchar`, global `octeon_bootinfo`, `octeon_bootbus_sem`.
- Dependencies/config: almost every Octeon subsystem appears here; boot descriptor from `fw_arg3`, `cvmx_bootmem`, many CSR families, optional `CONFIG_KEXEC`, EDAC initcalls, internal/appended/passed DT blobs, and memblock.
- Integration role: this is the root of Octeon platform bring-up; other files mostly consume state established here.
- Risks: bootloader ABI assumptions are pervasive; memory setup mixes bootmem allocator results with memblock and has special exclusions for PCIe holes/crashkernel; many silicon errata workarounds are model-specific.
- Study notes: key reading order is `prom_init` -> `device_tree_init` -> `plat_mem_setup`; `sysinfo` becomes authoritative here, including CPU, IO, DRAM, MAC, board, and clock data.

## `sources/bpf-next/arch/mips/cavium-octeon/smp.c`
- Purpose: Octeon SMP implementation, including CPU enumeration, secondary boot, mailbox/IPI handling, CIU3 mailbox-based IPIs for newer parts, and optional CPU hotplug support.
- Important symbols: `octeon_send_ipi_single`, `octeon_send_ipi_mask`, `mailbox_interrupt`, `octeon_boot_secondary`, `octeon_init_secondary`, `octeon_prepare_cpus`, `octeon_setup_smp`; hotplug helpers like `play_dead`, `octeon_update_boot_vector`.
- Dependencies/config: uses `cvmx_sysinfo` coremask data, CIU/CIU3 mailbox CSRs, `octeon_irq_setup_secondary`, and bootloader ABI from `octeon_boot.h`; hotplug paths depend on `CONFIG_HOTPLUG_CPU`.
- Integration role: registers `plat_smp_ops` chosen by `OCTEON_FEATURE_CIU3`, wiring generic Linux SMP services onto Octeon mailbox hardware and bootloader core-start protocol.
- Risks: secondary boot uses shared volatile globals for SP/GP/target core and waits with a fixed timeout; hotplug depends on bootloader support and fixed boot-vector memory; mailbox action bits must stay aligned with Linux SMP bit assignments.
- Study notes: older chips use a single mailbox IRQ with bit-decoded actions, while CIU3 systems allocate separate mailbox interrupts per function.

## `sources/bpf-next/arch/mips/cobalt/Makefile`
- Purpose: build manifest for the Cobalt machine support objects.
- Important symbols/config: unconditional objects include buttons/irq/lcd/led/mtd/reset/rtc/serial/setup/time; `pci.o` is gated by `CONFIG_PCI`.
- Dependencies/config: standard kbuild `obj-y` / `obj-$(CONFIG_PCI)` usage.
- Integration role: defines the machine-support compilation surface for `arch/mips/cobalt`.
- Risks: none in logic; build inclusion is straightforward.
- Study notes: useful as an index for platform code scope and optional PCI support.

## `sources/bpf-next/arch/mips/cobalt/buttons.c`
- Purpose: registers a simple platform device for Cobalt front-panel buttons.
- Important symbols: fixed MMIO resource `0x1d000000-0x1d000003`; initcall `cobalt_add_buttons`.
- Dependencies/config: platform-device core only.
- Integration role: exposes hardware presence to a separate driver by name `"Cobalt buttons"`.
- Risks: no DT/discovery; resource is hard-coded and always registered.
- Study notes: minimal pattern repeated across several Cobalt files: allocate device, add fixed resources, register at `device_initcall`.

## `sources/bpf-next/arch/mips/cobalt/irq.c`
- Purpose: Cobalt interrupt dispatch and controller initialization, combining GT641xx and legacy i8259 with MIPS CPU interrupt lines.
- Important symbols: `plat_irq_dispatch`, `arch_init_irq`.
- Dependencies/config: GT641xx IRQ helpers, i8259, MIPS CPU IRQ init, cascade IRQ registration.
- Integration role: routes IP2 to the GT641xx controller, IP6 to cascaded i8259, and IP3/IP4/IP5/IP7 directly to CPU IRQs.
- Risks: simple priority chain handles one pending source per entry; failed cascade IRQ requests are logged but not fatal.
- Study notes: unlike Octeon, this is a very small legacy controller stack with no IRQ domains.

## `sources/bpf-next/arch/mips/cobalt/lcd.c`
- Purpose: registers the Cobalt LCD MMIO block as a platform device.
- Important symbols: resource `0x1f000000-0x1f00001f`; initcall `cobalt_lcd_add`; device name `"cobalt-lcd"`.
- Dependencies/config: platform-device core.
- Integration role: provides a discoverable device node for an LCD driver.
- Risks: fixed-address registration only; no teardown.
- Study notes: boilerplate platform device publication, matching the pattern used by LEDs/buttons/RTC/UART.

## `sources/bpf-next/arch/mips/cobalt/led.c`
- Purpose: registers board-specific LED platform devices for Qube vs RaQ systems.
- Important symbols: resource `0x1c000000`; board switch on `cobalt_board_id`; device names `"cobalt-qube-leds"` and `"cobalt-raq-leds"`.
- Dependencies/config: `cobalt.h` for board IDs.
- Integration role: selects the correct LED driver binding based on detected board model.
- Risks: only two naming branches; unknown board IDs fall into the RaQ path.
- Study notes: board ID is treated as runtime platform identity, not build-time config.

## `sources/bpf-next/arch/mips/cobalt/mtd.c`
- Purpose: publishes the onboard flash as a `physmap-flash` platform device with one fixed `firmware` partition.
- Important symbols: `cobalt_mtd_partitions`, `cobalt_flash_data`, resource `0x1fc00000-0x1fc7ffff`, init `cobalt_mtd_init`.
- Dependencies/config: MTD physmap platform binding.
- Integration role: hard-wires a single flash geometry/partition layout into the platform.
- Risks: no probe error handling; partitioning is static and tiny by modern standards.
- Study notes: unlike Octeon’s dynamic flash probing, Cobalt uses a fixed platform-device declaration.

## `sources/bpf-next/arch/mips/cobalt/pci.c`
- Purpose: registers the GT64xxx PCI host controller resources for Cobalt systems.
- Important symbols: `cobalt_mem_resource`, `cobalt_io_resource`, `cobalt_pci_controller`, `cobalt_pci_init`.
- Dependencies/config: only built with `CONFIG_PCI`; uses `gt64xxx_pci0_ops` and GT64120 address macros.
- Integration role: informs generic MIPS PCI code about Cobalt’s host bridge windows and I/O mapping.
- Risks: assumes one fixed controller and static windowing.
- Study notes: `io_offset` is negative GT base offset, while `io_map_base` is a CKSEG1 mapping of the bridge’s I/O aperture.

## `sources/bpf-next/arch/mips/cobalt/reset.c`
- Purpose: machine halt/restart implementation plus a `"power-off"` LED trigger for visible shutdown indication.
- Important symbols: `power_off_led_trigger`, `cobalt_machine_halt`, `cobalt_machine_restart`, reset port `0x1c000000`, reset value `0x0f`.
- Dependencies/config: LED trigger framework, `cpu_wait`, raw MMIO write via `writeb`.
- Integration role: supplies machine hooks used by Cobalt setup code.
- Risks: restart assumes the magic write always works; halt is an infinite wait loop.
- Study notes: halt explicitly lights the power-off LED on RaQ before stopping CPUs.

## `sources/bpf-next/arch/mips/cobalt/rtc.c`
- Purpose: registers the RTC CMOS device with fixed IO ports and IRQ.
- Important symbols: IO resource `0x70-0x77`, IRQ `RTC_IRQ`, device name `"rtc_cmos"`, initcall `cobalt_rtc_add`.
- Dependencies/config: MC146818 RTC definitions and platform-device core.
- Integration role: legacy platform-device publication for the standard RTC driver.
- Risks: fixed legacy resources only.
- Study notes: mirrors the classic PC RTC mapping.

## `sources/bpf-next/arch/mips/cobalt/serial.c`
- Purpose: registers the Cobalt UART as a `serial8250` platform device with one memory-mapped port.
- Important symbols: `cobalt_serial8250_port`, MMIO resource `0x1c800000-0x1c800007`, IRQ `SERIAL_IRQ`, init `cobalt_uart_add`.
- Dependencies/config: board IDs from `cobalt.h`, `serial8250` platform data, `irq.h`.
- Integration role: early/normal serial support for boards that actually have a UART.
- Risks: Qube1 skips registration entirely; all port parameters are fixed.
- Study notes: the port uses `UPIO_MEM`, `UPF_IOREMAP`, `UPF_BOOT_AUTOCONF`, and `UPF_SKIP_TEST`, which is typical for board-wired 8250 blocks.

## `sources/bpf-next/arch/mips/cobalt/setup.c`
- Purpose: Cobalt machine setup covering system-type reporting, reserved I/O regions, IO port base mapping, firmware command line parsing, memory sizing, and early 8250 printk.
- Important symbols: `get_system_type`, `plat_mem_setup`, `prom_init`, `cobalt_reserved_resources`.
- Dependencies/config: board ID from `cobalt.h`, GT64120 IO base, memblock, reboot hooks from `reset.c`.
- Integration role: core platform entry point for Cobalt, analogous to Octeon’s `setup.c` but much smaller.
- Risks: firmware ABI is minimal and hard-coded (`fw_arg0` bit packing, `fw_arg1` argv pointer); memory size comes directly from firmware with no validation here.
- Study notes: reserves classic ISA DMA/keyboard port ranges because the SuperI/O chip occupies them even though Linux does not use those functions.

## `sources/bpf-next/arch/mips/cobalt/time.c`
- Purpose: calibrates the MIPS high-precision timer using GT64111 timer0 over a 100 ms PIT-driven interval.
- Important symbols: `plat_time_init`, `GT641XX_BASE_CLOCK`.
- Dependencies/config: PIT setup, GT641xx timer helpers, MIPS `read_c0_count`.
- Integration role: establishes `mips_hpt_frequency` for the platform.
- Risks: calibration relies on polling timer state transitions and assumes stable 50 MHz bridge timing.
- Study notes: timer0 state is sampled `HZ / 10` times to measure a 100 ms interval, then the delta is multiplied by 10.

## `sources/bpf-next/arch/mips/crypto/Kconfig`
- Purpose: placeholder Kconfig menu for MIPS CPU-accelerated crypto algorithms.
- Important symbols/config: only opens and closes `menu "Accelerated Cryptographic Algorithms for CPU (mips)"`.
- Dependencies/config: no selectable symbols are defined in this snippet.
- Integration role: reserves a config menu location for future or externally-added MIPS crypto options.
- Risks: none; currently empty.
- Study notes: paired with an effectively empty `Makefile`, so this subtree is scaffolding rather than active functionality here.

## `sources/bpf-next/arch/mips/crypto/Makefile`
- Purpose: placeholder kbuild file for MIPS crypto sources.
- Important symbols/config: no `obj-*` entries.
- Dependencies/config: none beyond standard kbuild semantics.
- Integration role: currently contributes no objects.
- Risks: none.
- Study notes: together with the empty `Kconfig`, this indicates no in-tree MIPS crypto implementation is enabled from this subtree in the provided snapshot.

## `sources/bpf-next/arch/mips/dec/Makefile`
- Purpose: build manifest for DECstation/DECsystem platform support.
- Important symbols/config: always builds bus-error, interrupt, platform, reset, setup, and time objects; `tc.o` under `CONFIG_TC`; `wbflush.o` under `CONFIG_CPU_HAS_WB`.
- Dependencies/config: standard kbuild conditionals.
- Integration role: defines the DEC machine-support surface and optional feature objects.
- Risks: none in logic.
- Study notes: useful roadmap for where platform-specific IRQ and bus-error code lives.

## `sources/bpf-next/arch/mips/dec/ecc-berr.c`
- Purpose: ECC-aware bus error handler for DEC systems with KN02/KN03/KN05-style memory error logic, supporting both exception and interrupt contexts.
- Important symbols: `dec_ecc_be_handler`, `dec_ecc_be_interrupt`, `dec_ecc_be_init`, private backend `dec_ecc_be_backend`, and platform init helpers `dec_kn02_be_init` / `dec_kn03_be_init`.
- Dependencies/config: DEC platform register definitions from `kn02.h`, `kn03.h`, `kn05.h`, `ecc.h`; uses ratelimiting, IRQ register access, trap helpers, and low-level MMIO ack semantics.
- Integration role: decodes hardware-reported timeout/overrun/ECC conditions, chooses fixup/fatal/discard actions, and performs ECC-correcting rewrites for certain single-bit cases.
- Risks: heavily hardware-specific syndrome tables and address adjustments; asynchronous interrupt path may have weak process attribution and falls back to fatal `die()` on unhandled cases.
- Study notes: the backend distinguishes CPU vs DMA, read vs write, and ECC vs non-ECC paths; single-bit ECC correction triggers a read-modify-write rewrite before acknowledging the error.

## `sources/bpf-next/arch/mips/dec/int-handler.S`
- Purpose: low-level DECstation interrupt dispatch in assembly, prioritizing pending CPU and ASIC/controller interrupts and tail-calling machine-specific handlers.
- Important symbols: `plat_irq_dispatch`, dispatch labels `kn02_io_int`, `kn02xa_io_int`, `kn03_io_int`, `cpu_all_int`, `asic_all_int`, `asic_dma_int`, plus fallback stubs `dec_intr_unimplemented` and `asic_intr_unimplemented`.
- Dependencies/config: MIPS CP0 cause/status, DEC interrupt tables `cpu_mask_nr_tbl` / `asic_mask_nr_tbl`, IOASIC/KN0x address macros, optional FPU support.
- Integration role: this is the first-level interrupt arbiter before control reaches C handlers like `dec_irq_dispatch`.
- Risks: priority is encoded in tables and bit-search code; only one interrupt is handled per entry/return cycle by design; table misinitialization drops into panic stubs.
- Study notes: the file documents platform IRQ topologies extensively in comments, which is valuable for understanding why the dispatch paths differ across KN01/KN02/KN02XA/KN03 systems.
