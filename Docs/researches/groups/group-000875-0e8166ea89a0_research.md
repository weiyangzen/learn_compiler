## `sources/bpf-next/arch/s390/pci/pci_bus.c`
Owns zPCI bus lifetime and the bridge from platform `zpci_dev` objects into Linux PCI core buses. Key paths are `zpci_bus_device_register()`, `zpci_bus_create_pci_bus()`, `zpci_bus_scan_bus()/scan_device()`, `zpci_bus_remove_device()`, refcounted list iteration via `zpci_bus_get_next()`, and per-device DMA window setup in `pci_dma_range_setup()`; dependencies are PCI core scan/remove APIs, MSI parent-domain helpers, DMA-direct offsets, and SR-IOV helpers from `pci_iov.c`. Integration-wise this is the central bus/domain registry for s390 zPCI; main risks are refcount/list races, `devfn` collisions, multifunction/VF topology assumptions, and cleanup asymmetry when slot or bus creation fails. Study note: follow register → create root bus/domain → add `zdev` → scan/remove flow.

## `sources/bpf-next/arch/s390/pci/pci_bus.h`
Public interface for the s390 zPCI bus layer. It exposes register/unregister, scan/remove helpers, safe iteration with `zpci_bus_for_each()`, zdev kref helpers, domain/resource helpers, and `zdev_from_bus()` lookup; it depends on `struct zpci_dev`/`struct zpci_bus` definitions from included PCI headers. Integration role is mostly contract and iteration safety; study note: this header tells you which bus operations other s390 PCI files are allowed to call.

## `sources/bpf-next/arch/s390/pci/pci_clp.c`
Implements CLP-based discovery/control for zPCI functions and exposes a `/dev/clp` misc interface for selected CLP commands. Important symbols are low-level `clp_req()/clp_get_ilp()`, function queries `clp_query_pci_fn()/clp_query_pci_fngrp()`, state transitions via `clp_set_pci_fn()` and wrappers `clp_enable_fh()/clp_disable_fh()`, list/search helpers for function handles, and ioctl dispatch in `clp_misc_ioctl()`; dependencies include s390 inline assembly, CLP request/response structs from UAPI/asm headers, and zPCI device management helpers such as `zpci_create_device()`. It integrates as the firmware-facing discovery/control plane for the rest of the zPCI stack; risks are strict request layout validation, retry/error-code handling, and the user ioctl path copying full pages in and out. Study note: separate “platform internal CLP usage” from “generic misc ioctl forwarding” when reading it.

## `sources/bpf-next/arch/s390/pci/pci_debug.c`
Provides zPCI debugfs and s390 debug-buffer plumbing for runtime stats and error/message logs. Key pieces are exported `pci_debug_msg_id`/`pci_debug_err_id`, `pci_perf_show()` plus write-to-enable/disable FMB collection, and per-device debugfs setup/teardown; it depends on debugfs, `asm/debug.h`, FMB structures on `zpci_dev`, and IOMMU counter accessors. Integration role is observability for PCI/FMB/IOMMU activity; risks are lock ordering around `fmb_lock` and `dom_lock`, and format-specific FMB field interpretation. Study note: the `statistics` file mixes hardware FMB data with software IOMMU counters.

## `sources/bpf-next/arch/s390/pci/pci_event.c`
Handles asynchronous PCI error and availability events from the platform and translates them into Linux PCI recovery/removal actions. Important flows are error recovery in `zpci_event_attempt_error_recovery()`, driver callback sequencing (`error_detected`, `mmio_enabled`, `slot_reset`, `resume`), stale-handle filtering in `__zpci_event_error()`, and availability-state transitions in `__zpci_event_availability()`; dependencies include CLP refresh/state queries, PCI error-recovery APIs, bus remove helpers, and status reporting. Integration role is event-driven lifecycle/error coordination between firmware, PCI core, and drivers; risks are state-machine races, stale event ordering, pass-through device exceptions, and permanent-failure escalation. Study note: map PEC codes to behavior before reasoning about recovery.

## `sources/bpf-next/arch/s390/pci/pci_fixup.c`
Contains a device-specific PCI early fixup for IBM ISM. The only symbol, `zpci_ism_bar_no_mmap()`, marks `pdev->non_mappable_bars = 1` via `DECLARE_PCI_FIXUP_EARLY`; it depends on vendor/device IDs and PCI fixup infrastructure. Integration role is narrowly to stop generic consumers from mmap’ing a special BAR; risk is limited to matching the intended device ID.

## `sources/bpf-next/arch/s390/pci/pci_insn.c`
Wraps s390 PCI instructions (`mpcifc`, `rpcit`, `pcilg`, `pcistg`, `pcistb`, etc.) with retry, exception-table, and logging logic. Key exported APIs are `zpci_mod_fc()`, `zpci_refresh_trans()`, `zpci_set_irq_ctrl()`, `__zpci_load()/zpci_load()`, `__zpci_store()/zpci_store()`, `__zpci_store_block()/zpci_write_block()`, and `zpci_barrier()`; dependencies are s390 facilities, inline asm, MIO static keys, and iomap metadata (`zpci_iomap_start`). Integration-wise this is the arch MMIO/control primitive layer beneath DMA, IRQ, and config access; risks are condition-code/status translation, busy-loop retry behavior, and correct MIO vs FH addressing choice. Study note: uppercase/lowercase log markers distinguish MIO and FH-backed variants.

## `sources/bpf-next/arch/s390/pci/pci_iov.c`
Implements SR-IOV-specific zPCI glue. Core functions are `zpci_iov_map_resources()` for VF BAR parenting, `zpci_iov_find_parent_pf()` to match VFs to PFs on a multifunction zbus using RID/devfn math, `zpci_iov_setup_virtfn()` to link sysfs/`physfn`, and `zpci_iov_remove_virtfn()` for removal; it depends on PCI SR-IOV core helpers and zbus topology. Integration role is to let zPCI VFs participate in Linux PF/VF relationships; main risk is the PF matching heuristic relying on accurate RID/stride semantics and only searching the current zbus. Study note: Linux `vfid` is zero-based while zPCI `vfn` is one-based.

## `sources/bpf-next/arch/s390/pci/pci_iov.h`
Header for optional SR-IOV zPCI hooks. It declares VF setup/removal/resource helpers and provides no-op stubs under `!CONFIG_PCI_IOV`; dependency is only generic PCI typing. Integration role is compile-time feature gating with minimal caller branching.

## `sources/bpf-next/arch/s390/pci/pci_irq.c`
Implements zPCI MSI delivery, including floating and CPU-directed adapter-interrupt modes, plus the per-bus parent MSI domain. Important symbols are registration helpers `zpci_set_irq()/zpci_clear_irq()`, interrupt handlers (`zpci_floating_irq_handler`, `zpci_directed_irq_handler`, fallback/remote paths), MSI domain ops (`zpci_msi_prepare`, `zpci_msi_domain_alloc/free`, `zpci_msi_teardown`), and parent-domain creation/removal; dependencies include s390 AIRQ/SIC APIs, MSI core/lib helpers, per-CPU support, and zPCI instruction wrappers. Integration role is the interrupt dataplane for all zPCI devices; risks are complex bit-vector bookkeeping, directed/fallback mode divergence, and correct teardown after partial allocation failures. Study note: the encoded parent `hwirq` is `(devfn << 16) | msi_index`.

## `sources/bpf-next/arch/s390/pci/pci_kvm_hook.c`
Defines and exports the global `struct zpci_kvm_hook zpci_kvm_hook`. There is no logic beyond symbol definition and `EXPORT_SYMBOL_GPL`; dependency is KVM host headers. Integration role is a hook point for VFIO/KVM zPCI support elsewhere; study note: this file is intentionally just linkage state.

## `sources/bpf-next/arch/s390/pci/pci_mmio.c`
Implements `s390_pci_mmio_write` and `s390_pci_mmio_read` syscalls for user MMIO access, with direct MIO fast paths and PFN-mapped fallback paths. Important helpers are the in-user asm copy routines (`__pcistb_mio_inuser`, `__pcistg_mio_inuser`, `__pcilg_mio_inuser`) plus `follow_pfnmap_*` validation for non-MIO systems; dependencies include s390 secondary-address-space uaccess helpers, VM/VMA APIs, and lower-level zPCI memcpy helpers. Integration role is a user ABI for PCI BAR access on s390; risks are strict length/page-boundary validation, dependence on `have_mio`, and subtle fault propagation across asm/uaccess/VMA paths. Study note: MIO mode avoids PFN lookup entirely.

## `sources/bpf-next/arch/s390/pci/pci_report.c`
Builds and sends human-readable PCI status reports to firmware via SCLP Write Event Data. Key symbols are `zpci_report_status()`, local debug dump formatting (`debug_log_view`), and the packed report payload/header structs; dependencies include `sclp_pci_report()`, the debug buffer infrastructure, and PCI device/driver state. Integration role is operator/platform reporting for events like recovery; risks are bounded report-buffer construction, optional absence of `pdev`, and differing behavior on protected virtualization hosts (`-ENODATA`). Study note: it appends a textual dump of `pci_debug_msg_id` into the firmware report.

## `sources/bpf-next/arch/s390/pci/pci_report.h`
Small declaration header for status reporting. It forward-declares `struct zpci_dev` and `zpci_report_status()`. Integration role is to decouple event code from report implementation.

## `sources/bpf-next/arch/s390/pci/pci_sysfs.c`
Defines zPCI-specific sysfs/bin attributes on PCI devices, slots, and firmware. Important pieces are attribute generators for IDs/topology, `recover_store()` for one-shot remove/disable/reenable/rescan recovery, `util_string` and `report_error` binary attributes, UID uniqueness exposure, and attribute groups for device/slot/firmware; dependencies include PCI sysfs internals, `sclp_pci_report()`, and zPCI device state locking. Integration role is the primary user-visible control/inspection surface; risks are kernfs/pci_rescan_remove lock choreography in recovery, one-shot attribute removal semantics, and raw report passthrough accepting user-provided payloads. Study note: `recover` intentionally self-removes to serialize attempts.

## `sources/bpf-next/arch/s390/purgatory/Makefile`
Build recipe for the s390 kexec purgatory blob. It builds a freestanding relocatable image from `head.o`, `purgatory.o`, `string.o`, `sha256.o`, and `mem.o`, links both `purgatory` and a non-`-r` `purgatory.chk`, then `objcopy`s a stripped `purgatory.ro`; dependencies pull SHA-256 and `mem.S` from other tree locations. Integration role is generating the embedded binary consumed by `kexec-purgatory.S`; risks are toolchain-flag sensitivity and unresolved-symbol detection relying on the extra `.chk` link.

## `sources/bpf-next/arch/s390/purgatory/head.S`
Assembly entrypoint for the code that runs between kernels during s390 kexec/crash-kexec. Core logic saves registers, verifies the SHA-256 digest, optionally returns to the old kernel on verification-only crash-kexec entry, otherwise swaps crash memory around itself using `MEMCPY`/`MEMSWAP`, and finally boots the new kernel with `diag 0x308`; dependencies are symbol slots populated from C/linker state and s390 low-level instructions/macros. Integration role is the executable control flow for purgatory; risks are self-relocation correctness, crash-memory swap boundaries, and delicate calling conventions around `%r2` and preserved state. Study note: there are two execution bases, `.base_crash` and `.base_dst`.

## `sources/bpf-next/arch/s390/purgatory/kexec-purgatory.S`
Embeds the generated `purgatory.ro` blob into the kernel image. It defines `kexec_purgatory`/`kexec_purgatory_end` via `.incbin` and exports `kexec_purgatory_size`; dependency is the build artifact from the purgatory Makefile. Integration role is binary packaging for the kexec loader path.

## `sources/bpf-next/arch/s390/purgatory/purgatory.c`
Implements the digest verification called from assembly purgatory code. `verify_sha256_digest()` walks `purgatory_sha_regions`, hashes them with `sha256_*`, and compares against `purgatory_sha256_digest`; dependencies are the crypto SHA-256 implementation and symbols supplied by the purgatory image. Integration role is integrity verification before entering the next kernel; risk is that every region slot is hashed exactly as present, so correctness depends on external population of `purgatory_sha_regions`.

## `sources/bpf-next/arch/s390/purgatory/purgatory.lds.S`
Custom linker script for the freestanding purgatory image. It fixes the image base at zero, lays out `.head.text`, `.text`, `.rodata`, `.data`, `.bss`, defines `_head`/`_text`/`_end` markers, and discards unwind/export sections; dependency is the generic vmlinux linker macros. Integration role is guaranteeing a minimal predictable layout for relocation/self-copy logic; study note: the script keeps `.bss` aligned for easy zeroing.

## `sources/bpf-next/arch/s390/purgatory/string.c`
Thin wrapper that reuses the generic string implementation with `__HAVE_ARCH_MEMCMP` defined. Integration role is to provide freestanding string routines inside purgatory with minimal duplicated code. Risk is only whatever symbols the included generic file expects under this constrained build.

## `sources/bpf-next/arch/s390/tools/Makefile`
Builds s390-specific host tools and generated headers. It defines `gen_facilities`, `gen_opcode_table`, and `relocs`, and wires generated outputs into `arch/$(ARCH)/include/generated/asm/{facility-defs,dis-defs}.h`; dependencies are host compiler, `opcodes.txt`, and standard Kbuild filechk patterns. Integration role is build-time generation of ABI/decoder metadata used elsewhere in the arch code.

## `sources/bpf-next/arch/s390/tools/gcc-thunk-extern.sh`
Small compile probe script for a specific GCC/binutils thunk configuration. It feeds a C snippet to the compiler and succeeds only if `-mindirect-branch=thunk-extern`/`-mfunction-return=thunk-extern` do not trigger a section-type conflict. Integration role is toolchain capability validation; study note: it is effectively a negative-regression test, not a runtime tool.

## `sources/bpf-next/arch/s390/tools/gen_facilities.c`
Host utility that converts lists of facility bit numbers into generated `#define` arrays matching the s390 “bit 0 is MSB” numbering scheme. Key data is `facility_defs[]` for `FACILITIES_ALS`, `FACILITIES_KVM`, and `FACILITIES_KVM_CPUMODEL`, with build-time feature gating via `CONFIG_HAVE_MARCH_*`; dependencies are libc allocation/stdio only. Integration role is producing generated capability masks for the kernel/KVM; risks are bit-order correctness and config-dependent output drift. Study note: it packs bits into 64-bit words with inverted bit numbering per Principles of Operation.

## `sources/bpf-next/arch/s390/tools/gen_opcode_table.c`
Host generator that parses opcode metadata from stdin and emits enums/initializers for the in-kernel s390 disassembler. Important logic includes format-to-type classification via `insn_type_table`, instruction ingestion, long-name table generation, grouped opcode table generation, and offset metadata; dependencies are only libc and the external opcode text input. Integration role is build-time disassembler table synthesis; risks are abrupt `exit(EXIT_FAILURE)` on malformed input and tight assumptions about opcode string shapes and instruction formats. Study note: it groups by opcode prefix and instruction-format nibble placement.

## `sources/bpf-next/arch/s390/tools/relocs.c`
Host-side ELF parser that extracts relocation offsets from s390 `vmlinux` and emits `.vmlinux.relocs_64`. Key stages are ELF header/section parsing with endian conversion, relocation table loading, filtering in `do_reloc()`, offset collection/sorting, and assembler-text emission; dependencies are libc ELF definitions and s390 relocation type knowledge. Integration role is relocation metadata generation for the boot image; risks are strict support for only a subset of relocation types and fatal exits on unexpected ELF layout. Study note: only `R_390_64` is emitted, while many PC-relative/GOT forms are ignored.

## `sources/bpf-next/arch/sh/Kbuild`
Top-level SH subdir composition. It always builds `kernel/ mm/ boards/`, conditionally adds `math-emu/` and `cchips/hd6446x/`, and marks `boot` for cleaning. Integration role is simply arch subtree object selection.

## `sources/bpf-next/arch/sh/Kconfig`
Primary architecture configuration for SuperH. It defines baseline arch selects/capabilities, processor-family and subtype choices, clock/timer/boot/bus/power menus, and important feature gates like `ARCH_SUPPORTS_KEXEC`, `SMP`, `GUSA`, and boot command-line policy; dependencies include many generic kernel Kconfig symbols plus subordinate SH Kconfig files. Integration role is the central feature matrix for the entire SH port; risks are dense dependency chains and legacy/board-specific options that can silently alter ABI/platform behavior. Study note: CPU subtype selection drives many later build flags and board menus.

## `sources/bpf-next/arch/sh/Kconfig.debug`
Debug-specific configuration for SH. It covers BIOS-based early console, stack debugging, reduced kernel stack size, IRQ stacks, code dump behavior, DWARF unwinding, optional BSS skipping, and `MCOUNT` enablement; dependencies are mostly `DEBUG_KERNEL` and platform capabilities. Integration role is debug/runtime instrumentation policy; key risk is that some options are explicitly high-overhead or marked broken/experimental.

## `sources/bpf-next/arch/sh/Makefile`
Main SH build logic and toolchain tuning. It chooses ISA/endianness flags, derives `KBUILD_IMAGE`, sets linker format/entry handling, includes CPU and board header paths, selects mach subdirs, and provides boot targets/`archhelp`; dependencies are heavily config-driven (`CONFIG_CPU_*`, `CONFIG_MCOUNT`, `CONFIG_DWARF_UNWINDER`, board configs). Integration role is the build-system backbone for SH; risks are compiler/binutils capability fallbacks and subtle flag differences across CPU families or endian modes. Study note: CPU subtype selection here directly shapes `-m*` codegen and assembler ISA tuning.

## `sources/bpf-next/arch/sh/boards/Kconfig`
Board-selection menu for SH. It enumerates many concrete boards, ties them to CPU subtypes and features like PCI/GPIOLIB/REGULATOR, includes board-family submenus, and adds a small per-board option block for Magic Panel R2. Integration role is board-level hardware composition on top of the CPU config; risk is mostly dependency sprawl and duplicated legacy platform variants.

## `sources/bpf-next/arch/sh/boards/Makefile`
Maps board config symbols to board object files and mach subdirectories. It conditionally includes standalone board files plus larger mach folders like `mach-se/`, `mach-dreamcast/`, and `mach-rsk/`. Integration role is straightforward board build selection.

## `sources/bpf-next/arch/sh/boards/board-apsh4a3a.c`
Board file for Alpha Project AP-SH4A-3A. It registers NOR flash partitions and an `smsc911x` NIC with dummy regulators, sets `extal` to 33.333 MHz, configures IRQ pins, and publishes boot mode pins through `sh_machine_vector`; dependencies are platform-device, flash, network, regulator, IRQ, and clock APIs. Integration role is early board description for a non-DT SH platform; risks are hard-coded physical addresses and mode-pin assumptions tied to factory DIP switch positions.

## `sources/bpf-next/arch/sh/boards/board-apsh4ad0a.c`
Board support for Alpha Project AP-SH4AD-0A. It is similar to AP-SH4A-3A but only registers the `smsc911x` NIC, sets `extal`, configures IRQ pins, and defines boot mode pins via machine vector. Integration role is minimal board wiring; risks are again fixed address/mode-pin assumptions and no dynamic hardware probing.

## `sources/bpf-next/arch/sh/boards/board-edosk7705.c`
Support file for the EDOSK7705 board. It sets up one `smc91x` Ethernet device, masks its IRQ with `make_imask_irq()`, and registers a minimal machine vector. Integration role is basic device/IRQ exposure for this legacy board; study note: there is almost no runtime logic beyond platform registration.

## `sources/bpf-next/arch/sh/boards/board-edosk7760.c`
Board file for EDOSK7760. It registers NOR flash with partitions, two SH7760 I2C controllers, and an `smc91x` NIC, while also setting IRQ pin mode during device init; dependencies include flash, I2C, SH interrupt helpers, and platform devices. Integration role is a fuller legacy board description; risks are direct BSC/MMIO assumptions and no error handling around platform registration.

## `sources/bpf-next/arch/sh/boards/board-espt.c`
Support for the ESPT-GIGA board. It exposes NOR flash and one `sh7763-gether` Ethernet device with MII PHY settings via static platform devices and a minimal machine vector. Integration role is platform enumeration for storage/network on this board; risk is mainly hard-coded addresses/IRQs.

## `sources/bpf-next/arch/sh/boards/board-magicpanelr2.c`
Large board-setup file for Magic Panel Release 2. It programs bus timing and a large amount of pin multiplexing/register state, resets and checks the LAN9115, registers `smsc911x`, heartbeat, and flash devices with regulators, and configures IRQ types/priorities in the machine vector path; dependencies span raw SoC register programming, GPIO, flash, IRQ controller, heartbeat, and network support. Integration role is board bring-up from bare pins/registers rather than DT; main risks are opaque magic register values, compile-time board revision branching, and ordering sensitivity in reset/mux setup. Study note: the setup path is the important part here, more than the static device arrays.

## `sources/bpf-next/arch/sh/boards/board-polaris.c`
Polaris board support centered on external bus configuration. It tweaks wait-state and bus-width registers, registers an `smsc911x` NIC and heartbeat device with dummy regulators, and installs an IPR-based external IRQ controller description; dependencies include raw register access, SH IPR interrupt support, and platform devices. Integration role is both bus-timing setup and platform enumeration; risk is direct mutation of board control registers without validation.

## `sources/bpf-next/arch/sh/boards/board-secureedge5410.c`
Support for the SnapGear SecureEdge5410. It adds an `EraseConfig` switch IRQ handler via `request_irq()`, sets external IRQ pins to individual mode, and exports a minimal machine vector; dependencies are mostly legacy IRQ APIs and board headers. Integration role is very small board-specific interrupt handling; study note: the only real device behavior here is the erase-switch notification.

## `sources/bpf-next/arch/sh/boards/board-sh2007.c`
Board file for SH-2007. It registers two `smsc911x` NICs and one `pata_platform` CompactFlash device, programs CS5 wait-control registers in setup, and configures external IRQ mode; dependencies include regulator, ATA platform, SMSC911x, and raw register access. Integration role is platform IO bring-up for network/storage; risks are fixed bus timings and no checked return from `platform_add_devices()`.

## `sources/bpf-next/arch/sh/boards/board-sh7757lcr.c`
Substantial board support for SH7757LCR. It wires heartbeat LEDs, four Ethernet MAC instances with MDIO-gate helpers, eMMC/MMC/SDHI, USBHS gadget mode, a fixed 3.3V regulator, SPI flash board info, and a very large GPIO pin-request block, then sets mode pins and IRQ pin groups via machine vector; dependencies are broad across Ethernet, MMC, USB, SPI, GPIO, and heartbeat subsystems. Integration role is full platform composition for this SoC board; risks are enormous pinmux boilerplate, hidden coupling in GPIO side effects, and reliance on specific register writes like SerMux mode. Study note: separate static device descriptions from the giant `sh7757lcr_devices_setup()` pinmux block.

## `sources/bpf-next/arch/sh/boards/board-sh7785lcr.c`
Board support for SH7785LCR with flash, USB host, SM501 graphics, PCA9564 I2C, heartbeat, custom power-off, and clock/mode-pin handling. Important details are dual I2C resource variants for prototype vs production, SM501 framebuffer init data, board-specific `pm_power_off`, and `extal` setup; dependencies include many subsystems plus direct PLD register access. Integration role is a feature-rich non-DT board file; risks are prototype/production address bifurcation, custom poweroff behavior, and manual SM501 DRAM programming. Study note: machine identity affects I2C resources through `mach_is_sh7785lcr_pt()`.

## `sources/bpf-next/arch/sh/boards/board-shmin.c`
Minimal SHMIN board support. It sets IO port base, configures IRQ0-3 pin/function mode through raw register writes, and installs a small machine vector. Integration role is early platform setup for a simple board; risk is limited to direct register constants.

## `sources/bpf-next/arch/sh/boards/board-titan.c`
Tiny Titan board support file. It only switches external IRQs into individual IRQ mode and defines a machine vector. Integration role is minimal interrupt configuration glue.

## `sources/bpf-next/arch/sh/boards/board-urquell.c`
Board support for the SH7786 Urquell platform. It registers heartbeat, an `smc91x` NIC, and NOR flash, enables USB-related GPIOs, unmasks LAN in a board register, defines power-off and mode-pin/clock init behavior, and registers SH-X3 SMP ops in setup; dependencies include GPIO, flash, network, raw board regs, and SMP hooks. Integration role is legacy board bring-up with SMP-aware setup; risks are direct board-register semantics and conditional clock init based on mode pins. Study note: `urquell_mode_pins()` reads live board state instead of synthesizing defaults.

## `sources/bpf-next/arch/sh/boards/mach-ap325rxa/Makefile`
Builds the AP325RXA mach directory from `setup.o` and `sdram.o`. Integration role is just selecting the board setup and suspend self-refresh assembly.

## `sources/bpf-next/arch/sh/boards/mach-ap325rxa/sdram.S`
Self-contained suspend/resume helper code for AP325RXA SDRAM. It defines start/end symbols for enter-self-refresh and leave-self-refresh sequences that manipulate SBSC registers and are meant to be copied into on-chip memory; dependencies are SH suspend infrastructure expecting these symbol ranges. Integration role is low-level suspend support; risk is strict dependence on exact register values and position-independent self-contained execution.

## `sources/bpf-next/arch/sh/boards/mach-ap325rxa/setup.c`
Comprehensive AP325RXA board file. It registers Ethernet, NOR/NAND flash, LCDC/backlight/panel callbacks, CEU camera capture with reserved DMA memory and GPIO lookup, two SDHI ports, fixed regulators, lots of pinmux/gpio setup, I2C devices, and self-refresh code registration; dependencies span clocks, DMA coherent memory declaration, media/video, MMC, flash, regulators, and memblock reservation. Integration role is full platform bring-up plus reserved-memory setup for CEU; risks are heavy pinmux/register sequencing, mixed old GPIO and gpiod APIs, and manual CEU coherent memory reservation/removal from memblock. Study note: `ap325rxa_mv_mem_reserve()` is critical to understanding CEU buffer placement.

## `sources/bpf-next/arch/sh/boards/mach-dreamcast/Makefile`
Dreamcast mach build file. It always builds `setup.o` and `irq.o`, and conditionally adds `rtc.o` when `CONFIG_RTC_DRV_GENERIC` is enabled. Integration role is simple mach-specific object selection.

## `sources/bpf-next/arch/sh/boards/mach-dreamcast/irq.c`
Implements Dreamcast Holly/System ASIC interrupt demultiplexing. It defines an `irq_chip` that masks/unmasks/acks hardware-event bits in EMR/ESR registers, maps SH IRQ 13/11/9 to virtual event IRQs in `systemasic_irq_demux()`, and allocates those descriptors in `systemasic_irq_init()`; dependencies are Dreamcast sysasic event numbering and generic IRQ APIs. Integration role is the core interrupt translation layer for Dreamcast peripherals; risks are correctness of event-bit mapping and register addressing, since the whole platform IRQ model depends on it.
