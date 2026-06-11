## `sources/bpf-next/drivers/gpib/ni_usb/ni_usb_gpib.c`
- Purpose: full USB transport driver for NI/MC/KUSB USB-to-GPIB adapters, bridging Linux USB probe/suspend/resume and the `gpib_interface` operations exposed to the GPIB core.
- Key symbols: `ni_usb_priv` state is used everywhere; bulk/control helpers (`ni_usb_send/receive_*`), protocol parsers (`ni_usb_parse_status_block`, `parse_board_ibrd_readback`, `ni_usb_parse_register_read_block`), initialization (`ni_usb_setup_init`, `ni_usb_init`), and hotplug lifecycle (`ni_usb_attach`, `ni_usb_detach`, `ni_usb_driver_*`).
- Protocol/configuration: the file manually builds NI USB command frames, status blocks, register read/write packets, and termination blocks; timeout handling is split between a device-specific timeout code (`ni_usb_timeout_code`) and host-side URB timers (`ni_usb_timeout_msecs`, `bulk_timer`).
- Dependencies and integration: depends on Linux USB core, `gpibP.h` board/event/status machinery, `nec7210`/`tnt4882` register constants, and `ni_usb_gpib.h` packet/ID definitions; the exported integration point is `ni_usb_gpib_interface`, while USB enumeration uses `ni_usb_bus_driver`.
- Concurrency model: global `ni_usb_hotplug_lock` serializes attach/detach/probe/disconnect; per-device mutexes split bulk, control, interrupt, and addressed-transfer paths; interrupt URBs and control polling cooperate to keep `board->status` and wait queues updated.
- Risks/study notes: attach/error paths are cleanup-heavy and visibly leak in some branches (`ni_usb_allocate_private()` succeeds, then `ni_usb_attach()` can return without freeing `board->private_data`); many protocol constants are empirical and documented as reverse-engineered; `ni_usb_serial_poll_status()` is a stub returning `0`; teardown locks some mutexes and frees the object without explicit unlock, so correctness relies on object disposal rather than balanced mutex lifecycle.

## `sources/bpf-next/drivers/gpib/ni_usb/ni_usb_gpib.h`
- Purpose: local ABI for the NI USB GPIB driver: USB IDs, endpoint numbers, protocol IDs, control requests, packet helpers, and the private structs shared with `ni_usb_gpib.c`.
- Important symbols: `ni_usb_priv` holds USB interface pointers, URBs, EOS state, mutexes, timer, product ID, and REN state; `ni_usb_status_block` models device responses; `ni_usb_register` models register transactions.
- Protocol configuration: enumerates device/product IDs for NI USB-B/HS/HS+, KUSB-488A, and MC USB-488; also encodes bulk packet IDs like `NIUSB_REG_WRITE_ID`, `NIUSB_IBRD_STATUS_ID`, and control requests like `NI_USB_WAIT_REQUEST` and `NI_USB_STOP_REQUEST`.
- Dependencies and integration: includes Linux USB/timer/mutex headers plus `gpibP.h`; inline helpers such as `ni_usb_bulk_register_write()`, `ni_usb_bulk_register_read()`, and `ni_usb_bulk_termination()` are the low-level packet builders used by the C file.
- Status model: `ni_usb_ibsta_monitor_mask` defines which GPIB `ibsta` bits the interrupt/polling path monitors, tying device protocol status back to the generic GPIB core flags.
- Risks/study notes: the header mixes device knowledge and wire-format helpers, so it is both a protocol map and a mini packet library; several “UNKNOWN” subdevice/register enums document incomplete reverse engineering rather than stable vendor documentation.

## `sources/bpf-next/drivers/gpib/pc2/Makefile`
- Purpose: Kbuild fragment for the PC2/PC2a GPIB driver.
- Important configuration: `obj-$(CONFIG_GPIB_PC2) += pc2_gpib.o` makes the single object conditional on `CONFIG_GPIB_PC2`.
- Dependencies and integration: no local composite objects or special flags; this driver builds as one translation unit and relies on global kernel/GPIB build settings elsewhere.
- Integration role: this is the entry point that exposes the PC2 family driver to the kernel build when the matching Kconfig symbol is enabled.
- Study note: there is no per-variant object split; all PC2, PC2a, CB7210, and NAT4882 support lives in `pc2_gpib.c`.

## `sources/bpf-next/drivers/gpib/pc2/pc2_gpib.c`
- Purpose: ISA/PC-style GPIB driver for PC2, PC2a, PC2/IIa, and related boards, mostly as a board-specific wrapper around the shared `nec7210` library.
- Key symbols: `pc2_priv` embeds `nec7210_priv` plus IRQ and interrupt-clear I/O metadata; most interface methods (`pc2_read`, `pc2_write`, `pc2_command`, etc.) directly delegate to `nec7210_*`.
- Hardware-specific logic: `pc2_interrupt()` and `pc2a_interrupt()` are the main board-specific pieces; PC2a must manually clear an external interrupt circuit via `CLEAR_INTR_REG(irq)` after reading `ISR1/ISR2`.
- Dependencies and integration: depends on `nec7210.h` and `gpibP.h`; exports four `gpib_interface` instances (`pc2_interface`, `pc2a_interface`, `pc2a_cb7210_interface`, `pc2_2a_interface`) and registers all of them from module init.
- Configuration/resource handling: attachment distinguishes plain PC2 versus PC2a-style sparse I/O layouts, validates legal PC2a base addresses/IRQs, optionally provisions ISA DMA behind `PC2_DMA`, and always requests a pseudo IRQ for polling ATN changes.
- Risks/study notes: the file has many partial-setup error returns without visible unwind of earlier `request_region`, `request_irq`, DMA, or private allocation state; DMA support is explicitly half-disabled unless the driver is adapted to `isa_register_driver`; `line_status` is left `NULL` for all interfaces, so those boards rely on generic status/update paths only.

## `sources/bpf-next/drivers/gpib/tms9914/Makefile`
- Purpose: Kbuild fragment for the shared `tms9914` support library.
- Important configuration: `obj-$(CONFIG_GPIB_TMS9914) += tms9914.o` builds one object when `CONFIG_GPIB_TMS9914` is enabled.
- Integration role: unlike the board drivers, this file builds a reusable controller implementation rather than a single hardware binding.
- Dependencies: no extra object list or flags; board-specific users link against the exported symbols from `tms9914.c`.
- Study note: the sparse Makefile matches the source layout; all functionality is concentrated in one library C file.

## `sources/bpf-next/drivers/gpib/tms9914/tms9914.c`
- Purpose: reusable controller library for TMS9914-like GPIB chips, exporting bus operations, interrupt handling, register access wrappers, and shared state-machine logic to board drivers.
- Key symbols: exported operations include `tms9914_take_control`, `tms9914_go_to_standby`, `tms9914_read`, `tms9914_write`, `tms9914_command`, `tms9914_interrupt_have_status`, `tms9914_board_reset`, and `tms9914_online`; most behavior is mediated through `tms9914_priv->state`, holdoff flags, poll config, and board status bits.
- Integration and dependencies: depends on `gpibP.h` for board state/events and `tms9914.h` for register macros/priv definitions; it is not a probe driver and instead exports symbols for board-specific modules to call.
- Core mechanics: implements PIO-based read/write flows with wait queues, END/EOS detection, holdoff management, command/address tracking, serial/parallel poll handling, and interrupt-driven updates of `board->status` and event queues.
- Notable design details: `tms9914_take_control_workaround()` explicitly avoids synchronous `tcs` on Agilent 82350B-style hardware; `tms9914_secondary_address()` only toggles APT interrupt handling and relies on interrupt-time `CPTR` checks for SAD acceptance.
- Risks/study notes: success/error return conventions deserve scrutiny because `pio_write()` returns `length` on success and `tms9914_write()` propagates that value, unlike the mostly-`0` success style used elsewhere in this subset; many behaviors depend on precise interrupt-to-waitqueue ordering, so studying `*_BN` state bits alongside callers is important.

## `sources/bpf-next/drivers/gpib/tnt4882/Makefile`
- Purpose: Kbuild fragment for NI TNT4882-family drivers.
- Important configuration: `obj-$(CONFIG_GPIB_NI_PCI_ISA) += tnt4882.o` and `tnt4882-objs := tnt4882_gpib.o mite.o` define a composite module/object.
- Integration role: this groups the board driver (`tnt4882_gpib.c`) with the NI MITE PCI bridge support (`mite.c`) under one config symbol.
- Dependencies: build output depends on both transport-side register logic and PCI bridge setup support.
- Study note: the split mirrors hardware layering: TNT4882 controller logic plus separate MITE bus-interface management.

## `sources/bpf-next/drivers/gpib/tnt4882/mite.c`
- Purpose: support code for NI’s MITE PCI interface chip, adapted from Comedi, used by TNT4882 PCI boards for BAR discovery, enablement, and MMIO mapping.
- Key symbols: global `mite_devices` list, `mite_init()` PCI scan, `mite_setup()` BAR enable/request/map, `mite_unsetup()` teardown, and `mite_cleanup()` list destruction.
- Dependencies and integration: depends on Linux PCI/MMIO APIs and `mite.h`; `tnt4882_gpib.c` searches `mite_devices` to bind a GPIB board to an unused PCI MITE instance.
- Resource model: BAR0 is mapped as MITE registers, BAR1 as DAQ/device registers, and `MITE_IODWBSR` is programmed with `daq_phys_addr | WENAB` to expose the board window.
- Risks/study notes: this code keeps its own global discovered-device list instead of relying on a rich PCI probe path; `mite_setup()` has intermediate-failure paths after region requests/mappings that do not visibly unwind earlier steps; `mite_cleanup()` only frees list nodes and decrefs `pci_dev`, leaving per-device BAR cleanup to explicit `mite_unsetup()` callers.

## `sources/bpf-next/drivers/gpib/tnt4882/mite.h`
- Purpose: header for the MITE PCI bridge support, defining the per-device struct, DMA-ring layout, exported helpers, and a large set of MITE register/bit macros.
- Important symbols: `struct mite_struct` carries PCI device pointers, MMIO mappings, physical addresses, a `used` flag, and a large embedded DMA descriptor ring; inline accessors `mite_irq()` and `mite_device_id()` expose PCI metadata.
- Configuration/ABI surface: register offsets such as `MITE_CHOR`, `MITE_CHCR`, `MITE_IODWBSR`, and bitfields like `CHOR_*`, `CHCR_*`, `CR_*`, `WENAB` encode the board-facing programming model for DMA and window setup.
- Dependencies and integration: includes `<linux/pci.h>` and is consumed by both `mite.c` and `tnt4882_gpib.c`.
- Study notes: this header is mostly a hardware register map; only a small visible subset is used in this work item, especially `MITE_IODWBSR`, `WENAB`, and the top-level device helpers.
- Risks: `CHCRPON` references `CHCR_CLR_CONT_IE`, which is not defined in the visible header, suggesting a stale macro or typo in unused register boilerplate; `mite_list_devices()` is declared but not defined in the provided subset.

## `sources/bpf-next/drivers/gpib/tnt4882/tnt4882_gpib.c`
- Purpose: main driver for NI TNT4882/NAT4882/NEC7210-compatible GPIB boards across PCI, ISA/ISA PnP, and optional PCMCIA transports, with accelerated FIFO paths for TNT-class hardware.
- Key symbols: `tnt4882_priv` wraps `nec7210_priv` plus MITE/PnP/IRQ state; low-level register access is handled by `tnt_readb()`/`tnt_writeb()` with NAT4882 paged-register support; accelerated data paths are `tnt4882_accel_read()` and `generic_write()`.
- Dependencies and integration: leans heavily on `nec7210` shared logic for baseline controller semantics, `mite` for PCI board discovery/mapping, Linux PCI/PnP/PCMCIA subsystems for bus attachment, and `tnt4882_registers.h` for TNT-specific registers/bits; many `gpib_interface` variants are registered to expose accel and non-accel board flavors.
- Hardware behavior: `tnt4882_init()` performs Turbo488 reset, 7210-mode selection, one-chip-mode setup, interrupt enabling, and initial holdoff; `tnt4882_internal_interrupt()` layers TNT ISR0/ISR3 processing on top of `nec7210_interrupt()`.
- Variant handling: PCI attachment chooses unused `mite_devices` entries and detects TNT5004 via `CSR`; ISA paths support TNT4882, NAT4882, and NEC7210 modes; PCMCIA support is compiled conditionally and reuses TNT4882-style I/O.
- Risks/study notes: several attach paths have visible resource-lifetime bugs or missing unwind, especially ISA/PCMCIA flows that request regions and map I/O but never assign `nec_priv->iobase`, so detach-time `release_region()`/reset checks can be skipped; `tnt4882_pci_probe()` is effectively a no-op, with actual PCI discovery happening later via `mite_init()` global scanning; PCMCIA code uses a single global `curr_dev`, so it is not obviously multi-card safe from the visible implementation.

## `sources/bpf-next/drivers/gpio/Kconfig`
- Purpose: top-level Kconfig for GPIO infrastructure and drivers, defining the core GPIO library, ABI options, shared helpers, and a very large menu of bus- and platform-specific GPIO drivers.
- Key configuration symbols: `GPIOLIB` is the main enable; supporting infrastructure includes `GPIOLIB_IRQCHIP`, `GPIO_CDEV`, `GPIO_CDEV_V1`, `GPIO_SYSFS`, `GPIO_SHARED`, `GPIO_GENERIC`, and `GPIO_REGMAP`; `GPIOLIB_FASTPATH_LIMIT` tunes stack-vs-heap buffering behavior.
- Integration role: this file is the selection hub that ties GPIO drivers to generic kernel subsystems such as IRQ domains, regmap, configfs, ACPI/OF enumeration, and auxiliary bus support.
- Organization: drivers are grouped by transport or integration model, including MMIO, port-mapped I/O, I2C/SPI/USB expanders, MFD-backed GPIO blocks, PCI GPIO expanders, virtual drivers, and debugging/test utilities.
- ABI and policy notes: the file explicitly marks sysfs GPIO as legacy/deprecated and defaults the character-device ABI on; it also gates many options with `COMPILE_TEST`, architecture symbols, or helper selects like `GPIO_GENERIC`.
- Risks/study notes: this is a dependency-dense configuration surface where defaults and `select` chains can materially change kernel size and subsystem coupling; the comments around deprecated ABI paths and helper symbols are important for understanding intended migration and maintenance direction.
