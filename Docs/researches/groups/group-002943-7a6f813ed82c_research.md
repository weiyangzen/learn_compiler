## `sources/bpf-next/drivers/parisc/lba_pci.c`
- Purpose: PA-RISC LBA/Elroy/Mercury PCI host bridge driver. It provides PCI config-space access, I/O-port accessors, resource discovery, root-bus creation, bus fixups, and a few device quirks.
- Important symbols/config:
  `elroy_cfg_ops` and `mercury_cfg_ops` implement two config-space access paths.
  `LBA_CFG_*` macros encode the fragile config-cycle workarounds for early Elroy/LBA revisions.
  `lba_fixup_bus()` claims host/bridge resources and routes IRQs via `iosapic_fixup_irq()`.
  `lba_pat_resources()` and `lba_legacy_resources()` build `struct resource` ranges from PAT firmware or legacy registers.
  `lba_driver_probe()` is the main attach path; it chooses cfg ops, initializes hardware, gathers resources, creates the PCI root bus, scans children, assigns resources on PAT systems, and finally locks down probing with `LBA_FLAG_SKIP_PROBE`.
  `lba_set_iregs()` is an exported helper used by SBA code to program IBASE/IMASK.
- Dependencies:
  Linux PCI core, parisc device/driver framework, PAT/PDC firmware calls, IOSAPIC support, and SBA/IOMMU helpers from `iommu.h` / `sba_iommu.c`.
- Integration role: this is the PA-RISC PCI host-controller side for LBA-based machines; SBA provides DMA/IOMMU, while this file handles discovery, config transactions, BAR windows, and IRQ plumbing.
- Risks:
  heavy reliance on posted-write flushes and revision-specific workarounds;
  config-cycle error handling is macro-heavy and easy to break;
  some paths intentionally ignore or truncate resource conflicts;
  bus numbering is firmware-influenced and later renumbered, so assumptions about stable bus IDs are unsafe.
- Study notes:
  focus first on `lba_driver_probe()`, `lba_hw_init()`, `lba_pat_resources()/lba_legacy_resources()`, then the two cfg-op implementations;
  note the split between legacy NPIOP access (`astro_iop_base`) and PAT PIOP-in-GMMIO access;
  the late PCI fixups at the bottom hide broken built-in devices by zeroing `dev->device`.

## `sources/bpf-next/drivers/parisc/led.c`
- Purpose: chassis LED/LCD support for PA-RISC systems, plus Linux LED-class exposure for board LEDs.
- Important symbols/config:
  `lcd_info` caches firmware or fallback LCD geometry and command bytes.
  `led_ASP_driver()`, `led_LASI_driver()`, and `led_LCD_driver()` are backend writers for different hardware styles.
  `lcd_print()` buffers text and `lcd_print_now()` pushes it to LCD hardware.
  `register_led_driver()` selects the backend and registers the platform LED driver plus reboot notifier.
  `early_led_init()` queries PDC chassis info, with KittyHawk-specific fallback defaults.
  `startup_leds()` registers the synthetic `platform-leds` device so LED classdevs appear.
- Dependencies:
  PDC chassis-info firmware call, low-level GSC MMIO helpers, LED subsystem, reboot notifier, platform bus.
- Integration role: bridges PA-RISC firmware/hardware-specific LED/LCD control into generic Linux LED triggers such as `tx`, `rx`, `disk-activity`, `heartbeat`, and `panic`.
- Risks:
  global mutable state (`lastleds`, `lcd_text`, `led_func_ptr`) with no locking;
  backend registration is one-shot and assumes a single chassis display;
  direct register writes with microsecond delays mean timing-sensitive behavior.
- Study notes:
  the LED class integration is structurally separate from the firmware detection path;
  LCD-only systems bypass LED logic and print immediately;
  reboot notifier only updates display text, it does not explicitly disable LED updates.

## `sources/bpf-next/drivers/parisc/pdc_stable.c`
- Purpose: sysfs interface for PA-RISC PDC stable storage, including boot paths, flags, OS ID, and OS-dependent storage regions.
- Important symbols/config:
  `struct pdcspath_entry` models one stable-storage path slot with cached `pdc_module_path`, device resolution, lock, and kobject.
  `pdcspath_fetch()` reads a path from firmware and resolves it to a Linux device.
  `pdcspath_store()` writes modified path data back to firmware.
  `pdcspath_hwpath_*` and `pdcspath_layer_*` expose editable path and layer attributes.
  `pdcs_auto_*`, `pdcs_osdep*_*`, `pdcs_fastsize_read()`, etc. back the root `/sys/firmware/stable` attributes.
  `pdc_stable_init()` creates `/sys/firmware/stable` and `stable/paths/*`.
- Dependencies:
  PDC stable-storage read/write APIs, hardware-path conversion helpers, sysfs/kobject/kset infrastructure, capability checks.
- Integration role: persistent firmware configuration surface for boot path selection and firmware-owned state, surfaced to userspace as sysfs.
- Risks:
  writes go straight to firmware stable storage and can corrupt boot settings;
  parsing is permissive, especially for `layer` writes;
  lock coverage is manual and mixed with sysfs link manipulation;
  capability gates exist, but many reads still trigger firmware access.
- Study notes:
  primary path stores the autoboot/autosearch/timer flags;
  `ready` state has three meanings: unread, cached, and kobject-registered;
  OS-dependent writes are only allowed when `pdcs_osid == OS_ID_LINUX`.

## `sources/bpf-next/drivers/parisc/power.c`
- Purpose: PA-RISC soft power-button polling driver with optional QEMU power-off handling and panic-path recovery.
- Important symbols/config:
  `kpowerswd()` is the worker thread; it polls either a firmware-provided MMIO power register or a Gecko CPU diagnostic register bit.
  `process_shutdown()` requires a sustained press for `POWERSWITCH_DOWN_SEC * POWERSWITCH_POLL_PER_SEC` polls, prints to LCD, and sends `SIGINT` to `cad_pid`.
  `power_sysctl_table` exposes `kernel/soft-power`.
  `parisc_panic_event()` re-enables the firmware button path on panic.
  `qemu_power_off()` uses a firmware register write for SeaBIOS/QEMU shutdown.
- Dependencies:
  PDC soft-power APIs, LCD display helper from `asm/led.h`, kthread API, sysctl registration, panic notifier, sys-off handlers.
- Integration role: userspace-visible soft power behavior for PA-RISC machines; it mediates between firmware button status and Linux shutdown semantics.
- Risks:
  polling, not interrupt-driven;
  Gecko diagnostic-bit behavior is documented as potentially sticky after release;
  shutdown logic depends on `kill_cad_pid()` succeeding or falls back to hard power-off.
- Study notes:
  `SYSCTL_FILENAME` is stale commentary; actual proc/sys entry registered is `kernel/soft-power`;
  when disabled, the thread sleeps for `HZ`, otherwise for `HZ/2`;
  QEMU only registers the sys-off handler if firmware reports an MMIO soft-power register.

## `sources/bpf-next/drivers/parisc/sba_iommu.c`
- Purpose: SBA/IOC IOMMU and DMA-mapping implementation for PA-RISC Astro/Ike/Reo/Pluto-class systems.
- Important symbols/config:
  `sba_ops` is the `dma_map_ops` implementation: single-buffer map/unmap, SG map/unmap, alloc/free, and `dma_supported`.
  `sba_search_bitmap()`, `sba_alloc_range()`, and `sba_free_range()` manage IOVA space via a bitmap over the PDIR.
  `sba_io_pdir_entry()` writes one hardware PDIR entry including coherence index bits.
  `sba_mark_invalid()` invalidates PDIR entries and issues IOC purge commands.
  `sba_ioc_init()` and `sba_ioc_init_pluto()` size IOVA space, allocate/program the PDIR, and configure IBASE/IMASK/TCNFG.
  `sba_hw_init()` discovers IOC instances and configures rope/IOC registers.
  `sba_get_iommu()`, `sba_directed_lmmio()`, and `sba_distributed_lmmio()` are cross-file helpers consumed by LBA code.
- Dependencies:
  DMA API, scatterlist/iommu helper library, parisc device model, PAT/PDC detection, low-level MMIO, procfs.
- Integration role: the PA-RISC DMA translation backend paired with PCI host bridge code such as `lba_pci.c`; it owns IOVA allocation and PDIR programming for PCI devices.
- Risks:
  extremely hardware-specific with multiple revision workarounds, including PA8700 “Piranha” placement constraints;
  resource exhaustion panics the kernel;
  macros and delayed-free behavior make correctness hard to audit;
  several debug/sanity paths are compile-time only.
- Study notes:
  start with `sba_driver_callback()`, `sba_hw_init()`, `sba_common_init()`, then follow `sba_map_single()`/`sba_unmap_phys()` and SG variants;
  Pluto/ZX1 differs materially because firmware preprograms a safe IOVA window;
  `/proc/bus/runway/sba_iommu*` or `/proc/bus/mckinley/sba_iommu*` expose runtime state when procfs is enabled.

## `sources/bpf-next/drivers/parisc/superio.c`
- Purpose: support for the NS87560 Super I/O complex on some PA-RISC workstations, mainly to bootstrap legacy IRQ routing and expose serial/parallel functionality.
- Important symbols/config:
  `superio_init()` is a `PCI_FIXUP_FINAL` hook that programs PCI config space, initializes the cascaded 8259 PICs, enables the USB regulator, and installs the shared parent IRQ handler.
  `superio_interrupt()` polls PIC1, identifies the active local IRQ, dispatches with `generic_handle_irq()`, and EOIs PIC1.
  `superio_fixup_irq()` maps SuperIO functions to internal legacy IRQ numbers and records function-1/function-2 devices for later init.
  `superio_serial_init()` and `superio_parport_init()` register 8250 and parport-PC devices using BARs discovered from function 1.
  `superio_fixup_pci()` forces native mode on function-0 IDE.
- Dependencies:
  PCI fixup mechanism, 8250 serial core, parport PC core, PA-RISC IRQ layer, low-level I/O port access.
- Integration role: early board-specific glue enabling the non-standard interrupt topology where multiple legacy blocks route through the legacy I/O function instead of PCI-spec-compliant INTx delivery.
- Risks:
  the code explicitly calls the chip “horrid” and relies on undocumented config registers;
  IRQ routing is non-standard and manually programmed;
  several failure paths use `BUG()` rather than graceful degradation.
- Study notes:
  initialization order matters: PIC programming must happen before USB/IDE children rely on interrupts;
  the actual PCI driver’s `probe` mostly defers to other subsystem drivers after the fixups have established IRQ routing.

## `sources/bpf-next/drivers/parisc/wax.c`
- Purpose: driver for the WAX GSC ASIC, mainly IRQ-controller-style setup for child devices.
- Important symbols/config:
  `wax_init_chip()` allocates a `gsc_asic`, claims a fixed GSC interrupt, requests the parent IRQ, programs the interrupt address register, and then invokes generic GSC setup/fixups.
  `wax_choose_irq()` maps known child `sversion` values to hardcoded IRQ lines and optional secondary IRQs.
  `wax_init_irq()` masks and clears interrupt state in the ASIC.
- Dependencies:
  GSC infrastructure from `gsc.h`, parisc device framework, interrupt subsystem, low-level GSC MMIO.
- Integration role: board bus/ASIC glue for PA-RISC systems with WAX, enabling downstream serial, i8042, and EISA devices to get Linux IRQ assignments.
- Risks:
  IRQ mapping is table-driven by `sversion` and falls through silently for unknown children;
  fixed top-level interrupt (`WAX_GSC_IRQ`) assumes platform wiring;
  minimal error recovery once partial setup has happened.
- Study notes:
  this file is small and mostly delegates to generic GSC helpers;
  note the special case where EISA may be a sibling, not a child, so `gsc_fixup_irqs()` is run on the parent as well.

## `sources/bpf-next/drivers/parport/Kconfig`
- Purpose: Kconfig menu for the parport subsystem and its low-level drivers.
- Important symbols/config:
  `PARPORT` is the top-level tristate.
  `PARPORT_PC` depends on `ARCH_MIGHT_HAVE_PC_PARPORT || PCI` and `HAS_IOPORT`.
  `PARPORT_PC_SUPERIO` is explicitly disabled on `PARISC`.
  `PARPORT_GSC` defaults to `GSC` and selects `PARPORT_NOT_PC`.
  `PARPORT_1284` gates advanced IEEE 1284 code, including `daisy.o` and `probe.o` in the Makefile.
- Dependencies:
  architecture booleans such as `GSC`, `SGI_IP32`, `AMIGA`, `ATARI`, `SBUS`, plus PCI/PCMCIA/8250 prerequisites.
- Integration role: compile-time selector tying generic parport code to architecture-specific backends, including the PA-RISC paths via `PARPORT_GSC` and SuperIO-driven `PARPORT_PC`.
- Risks:
  PA-RISC has two distinct hardware stories here: GSC-native parport and PC-style SuperIO; misconfiguration can build the wrong backend.
- Study notes:
  the help text explicitly documents the PA-RISC exception for `PARPORT_PC`;
  `PARPORT_NOT_PC` is a silent helper symbol used by non-PC drivers.

## `sources/bpf-next/drivers/parport/Makefile`
- Purpose: build rules for the parport subsystem.
- Important symbols/config:
  `parport-objs := share.o ieee1284.o ieee1284_ops.o procfs.o`.
  `daisy.o` and `probe.o` are only added when `CONFIG_PARPORT_1284=y`, not `m`.
  Low-level drivers are individually tied to their config symbols, including `parport_gsc.o`, `parport_amiga.o`, `parport_atari.o`, and `parport_pc.o`.
- Dependencies:
  direct mapping from Kconfig symbols to object composition.
- Integration role: expresses that IEEE 1284 core is always part of `parport.o`, while transport-specific backends are separate modules/objects.
- Risks:
  the `ifeq ($(CONFIG_PARPORT_1284),y)` condition means daisy/probe are omitted for modular `PARPORT_1284`, which is intentional but easy to overlook during config analysis.
- Study notes:
  use this together with `Kconfig` to understand which files are reachable on PA-RISC versus other architectures.

## `sources/bpf-next/drivers/parport/daisy.c`
- Purpose: IEEE 1284.3 daisy-chain and multiplexor topology discovery and device opening logic.
- Important symbols/config:
  global `topology` list stores discovered `daisydev` records keyed by canonical device number.
  `parport_daisy_init()` discovers mux ports, clones `parport` instances for mux lanes, assigns daisy addresses, and probes device IDs.
  `clone_parport()` aliases a physical port for mux children.
  `cpp_daisy()` and `cpp_mux()` send command packets over the parallel port.
  `parport_open()` resolves a canonical device number into a registered `pardevice`.
- Dependencies:
  parport core APIs, IEEE 1284 device-id support, scheduler/signal helpers, spinlock protection for topology.
- Integration role: optional topology layer above the raw parport hardware, enabling multiple daisy-chained or multiplexed peripherals to be enumerated and addressed.
- Risks:
  global topology state spans all ports;
  repeated probe/reset flows depend on specific timing and status-line behavior;
  device-numbering gaps are acknowledged as poorly handled.
- Study notes:
  discovery is lazy per port and also registers a small `parport_driver` (`daisy_drv`) to stay integrated with port announcements;
  `assign_addrs()` both assigns daisy addresses and opportunistically fetches device IDs.

## `sources/bpf-next/drivers/parport/ieee1284.c`
- Purpose: generic IEEE 1284 negotiation, timeout/wait logic, interrupt wakeups, and high-level read/write dispatch for parport.
- Important symbols/config:
  `parport_wait_event()`, `parport_poll_peripheral()`, and `parport_wait_peripheral()` implement layered waiting strategies.
  `parport_negotiate()` drives the IEEE 1284 negotiation state machine and sets `port->ieee1284.mode/phase`.
  `parport_ieee1284_interrupt()` wakes waiters and acknowledges reverse-channel data availability.
  `parport_write()` and `parport_read()` dispatch to low-level ops or software-emulated helpers based on current mode.
  `parport_set_timeout()` controls device inactivity timeout behavior.
- Dependencies:
  parport core structures and mode constants, timers, interrupts, scheduler/signal helpers, optional `CONFIG_PARPORT_1284`.
- Integration role: central mode/state machine shared by all low-level parport drivers; hardware-specific drivers supply primitives, this file supplies protocol flow.
- Risks:
  lots of protocol state lives in `port->ieee1284.phase` and must stay consistent with low-level direction changes;
  mixed busy-wait and sleep-based timing paths are sensitive to caller context and timeout configuration.
- Study notes:
  `CONFIG_PARPORT_1284` changes behavior substantially; without it, most advanced paths are stubbed or fail;
  mode transitions often terminate back to compatibility mode before renegotiating.

## `sources/bpf-next/drivers/parport/ieee1284_ops.c`
- Purpose: generic implementations of IEEE 1284 transfer operations used by low-level drivers when they lack specialized hardware routines.
- Important symbols/config:
  `parport_ieee1284_write_compat()` handles classic forward writes with timeout/yield behavior.
  `parport_ieee1284_read_nibble()` and `parport_ieee1284_read_byte()` implement reverse transfers.
  `parport_ieee1284_ecp_*` implement ECP forward/reverse data and command channels, including direction changes and RLE handling.
  `parport_ieee1284_epp_*` implement software EPP transactions.
- Dependencies:
  parport ops such as read/write data/control/status, peripheral wait helpers from `ieee1284.c`, scheduler/signal support.
- Integration role: reusable protocol engine beneath hardware drivers like Amiga/Atari and likely PC/GSC ports when they wire these helpers into `struct parport_operations`.
- Risks:
  protocol code assumes low-level ops obey required side effects and polarity;
  ECP RLE/channel-command handling is subtle and easy to regress;
  several loops rely on precise timing and status semantics rather than explicit hardware capability discovery.
- Study notes:
  this file is architecture-agnostic by design;
  many low-level drivers simply assign these helpers directly in their ops tables.

## `sources/bpf-next/drivers/parport/multiface.h`
- Purpose: small header defining register-base offsets for Multiface-related hardware.
- Important symbols/config:
  `DUARTBASE`, `PITBASE`, `ROMBASE`, `PIABASE`, and `PIA_REG_PADWIDTH`.
- Dependencies:
  none visible beyond inclusion by driver code elsewhere.
- Integration role: hardware layout constants for specific multi-function parallel/serial boards.
- Risks:
  no typing or access helpers here; consumers must interpret offsets correctly.
- Study notes:
  this is purely declarative and contains no behavior.

## `sources/bpf-next/drivers/parport/parport_amiga.c`
- Purpose: low-level parport backend for the Amiga built-in parallel port.
- Important symbols/config:
  `pp_amiga_ops` wires Amiga register accessors plus generic IEEE 1284 helpers into the parport core.
  `amiga_write_data()` and `amiga_read_data()` access `ciaa.prb`; writes implicitly strobe in hardware.
  `amiga_read_status()` maps CIA status bits into PC-style `PARPORT_STATUS_*`.
  `amiga_data_forward()` / `amiga_data_reverse()` switch the data-direction register.
  `amiga_parallel_probe()` registers the port and IRQ through the platform bus.
- Dependencies:
  Amiga CIA hardware definitions, platform driver framework, parport core, generic IEEE 1284 ops, IRQ handler `parport_irq_handler`.
- Integration role: architecture-specific backend exposing the built-in Amiga port through the generic parport API.
- Risks:
  some control semantics are unimplementable in software and are faked;
  read/write data accesses also trigger `/STROBE`, which may surprise generic callers.
- Study notes:
  the driver is probe-only via `module_platform_driver_probe()`, so the `__refdata` annotation on the driver struct avoids section mismatch warnings;
  hardware capability is narrower than PC-style ports despite using the same higher-level API.

## `sources/bpf-next/drivers/parport/parport_atari.c`
- Purpose: low-level parport backend for the Atari built-in parallel port.
- Important symbols/config:
  `parport_atari_ops` exposes Atari YM/MFP register operations and reuses generic IEEE 1284 helpers.
  `parport_atari_read/write_data()` and control accessors use the sound chip registers under local IRQ disable.
  `parport_atari_read_status()` only provides BUSY plus constant SELECT/ERROR semantics.
  `parport_atari_init()` performs one-shot built-in-port setup, registers the port, and requests the busy IRQ.
- Dependencies:
  Atari hardware headers, IRQ subsystem, parport core, generic IEEE 1284 ops.
- Integration role: another architecture-specific low-level provider beneath the common parport stack.
- Risks:
  data path is output-only in practice; `data_reverse()` is empty;
  status/control modeling is sparse, so advanced IEEE 1284 modes may be only partially meaningful.
- Study notes:
  unlike the Amiga driver, this one is simple `module_init/module_exit` rather than platform-device based;
  interrupt polarity and port direction are programmed directly through Atari-specific MFP/YM registers.
