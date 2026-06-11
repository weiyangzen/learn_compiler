## `sources/bpf-next/drivers/gpib/hp_82341/hp_82341.c`
HP 82341A/B/C/D board driver that wraps a `tms9914_priv` core and optionally uses the board FIFO for accelerated transfers; `hp_82341_accel_read()`, `hp_82341_accel_write()`, `hp_82341_attach()`, firmware/Xilinx helpers, and `hp_82341_interrupt()` are the main implementation points. Dependencies are Linux ISA PnP/IRQ/IO-port APIs plus `tms9914_*`; integration is through two `gpib_interface` registrations (`hp_82341_unaccel` and `hp_82341`). Risks visible here: many attach failure paths return without releasing prior regions/private state, accelerated read/write mix FIFO and chip-level holdoff state carefully and are timing-sensitive, and the accelerated interface omits `.serial_poll_status`, unlike the unaccelerated one.

## `sources/bpf-next/drivers/gpib/hp_82341/hp_82341.h`
Board-private header defining `struct hp_82341_priv`, fixed firmware sizes, four IO regions, register maps for region 0/1/3, and bitfields for config/mode/event/stream/buffer control plus 82341D ISA PnP GPIO bits. It depends on `tms9914.h` and `gpibP.h`, and its `IRQ_SELECT_BITS()` helper is central to attach-time IRQ programming. Study the split between C and D hardware variants: C reads status via normal ports, D uses ISA PnP sideband registers.

## `sources/bpf-next/drivers/gpib/include/amcc5920.h`
Small support header for AMCC 5920 PCI bridge programming: register offsets, interrupt bits, and helpers to compose pass-through wait-state/prefetch/PTADR/write-FIFO settings. Integration role is board-driver-side PCI bridge setup, notably in the Ines driver. Risk is mostly ABI-level: the helpers assume region numbers are 1-based and pack fields by 8-bit region slots.

## `sources/bpf-next/drivers/gpib/include/amccs5933.h`
Defines AMCC S5933 mailbox/interrupt/bus-master register offsets and selector helpers such as `INCOMING_MAILBOX_REG()`, `INBOX_*_BITS()`, and `OUTBOX_*_BITS()`. It is binary-tooling support for PCI-bridge-based GPIB boards, not a standalone driver API. Study note: the `extern inline` style is old and kernel-version-sensitive.

## `sources/bpf-next/drivers/gpib/include/gpibP.h`
Internal core header exposing driver registration, PCI matching helpers, pseudo-IRQ helpers, event queue functions, and global core state (`board_array`, `registered_drivers`). It sits above `gpib_types.h`, `gpib_proto.h`, `gpib_cmd.h`, and Linux GPIB userspace ABI headers, so most drivers include this rather than lower-level pieces directly. Research focus should be the boundary: board drivers implement `gpib_interface`, core code consumes it.

## `sources/bpf-next/drivers/gpib/include/gpib_cmd.h`
Encodes IEEE-488/GPIB command bytes and address helpers: `MLA`, `MTA`, `MSA`, command-group predicates, and address equality/restriction helpers. It is pure protocol vocabulary used by controller implementations and the common layer. Study note: several values intentionally overlap by command-group context (`SAD`/`PPE`), so decoding must use the helper predicates rather than raw value equality.

## `sources/bpf-next/drivers/gpib/include/gpib_pci_ids.h`
Fallback vendor/device ID definitions for AMCC, CBoards, and Quancom hardware. Its role is compatibility glue for drivers that want these IDs even if the platform headers do not provide them. No logic here beyond guarding duplicate macro definitions.

## `sources/bpf-next/drivers/gpib/include/gpib_proto.h`
Prototype header for the common GPIB character-device/core operations (`ibopen`, `ibioctl`, `ibrd`, `ibwrt`, `ibwait`, timers, autopoll helpers, etc.) plus `usec_to_jiffies()`. It integrates the board-driver layer with the file-operation and timeout machinery. Study note: timeouts are rounded up with an added base jiffy, which matters for user-visible latency behavior.

## `sources/bpf-next/drivers/gpib/include/gpib_state_machines.h`
Minimal state enums for talker and listener roles. It is shared by `nec7210` and `tms9914` private structs to track addressing state transitions. Low risk, but important for interpreting status-updating logic elsewhere.

## `sources/bpf-next/drivers/gpib/include/gpib_types.h`
Core type contract for the subsystem: `gpib_board_config`, the large `gpib_interface` vtable, queue types, pseudo-IRQ support, `gpib_board`, descriptor/status-queue/file-private structs, and locking/order comments. This is the primary integration ABI between board drivers and the common layer; most visible driver behavior is constrained by the function-pointer semantics documented here. Risks/study points are the concurrency expectations (`user_mutex` before other locks, `wait` queue semantics for timeout injection) and the many optional callbacks/bitfields that drivers may partially implement.

## `sources/bpf-next/drivers/gpib/include/nec7210.h`
Public library header for NEC7210-like chips, defining `struct nec7210_priv`, its state bits, IO wrapper callbacks, and the exported controller operations/utility/interrupt functions. It depends on the state-machine header, `gpib_types.h`, and `nec7210_registers.h`; board drivers like Ines embed this struct and forward their `gpib_interface` methods to these helpers. Study note: the private struct keeps software shadows of hardware registers, so writes should generally go through helper functions rather than raw port writes.

## `sources/bpf-next/drivers/gpib/include/nec7210_registers.h`
Register numbers, bit definitions, auxiliary commands, and chip variants for the NEC7210 family and close relatives. This is the hardware vocabulary used heavily by `nec7210.c` and board-specific wrappers. Risks are mostly interpretation risks: several register numbers alias depending on read/write mode, and AUX commands mix “set/clear” and “immediate execute” semantics.

## `sources/bpf-next/drivers/gpib/include/plx9050.h`
PLX9050/9052 PCI bridge register offsets and bit definitions, plus `PLX9050_PCI_RETRY_DELAY_BITS()`. It is used by PCI board drivers to enable/disable local interrupts and tweak bridge control. Study note: this is bridge-level plumbing, not GPIB protocol logic.

## `sources/bpf-next/drivers/gpib/include/quancom_pci.h`
Tiny Quancom PCI helper header defining the IRQ control/status register and its clear/enable bits. Its integration role is limited to the Quancom branch in the Ines PCI driver. Important behavioral detail: any write clears the interrupt.

## `sources/bpf-next/drivers/gpib/include/tms9914.h`
Public library header for TMS9914-compatible chips: `struct tms9914_priv`, holdoff modes, state bits, IO wrappers, controller operations, and register/bit definitions. HP 82341 embeds this and forwards most of its interface through `tms9914_*` helpers, with FIFO acceleration layered on top. Study note: the holdoff-related fields (`holdoff_mode`, `holdoff_active`, flags) are central to safe read-end detection.

## `sources/bpf-next/drivers/gpib/include/tnt4882_registers.h`
Register and bit definitions for National Instruments TNT4882/TNT5004-style chips, including alternate-page/AUX commands and FIFO/status registers. It is support vocabulary for board drivers targeting TNT-class hardware. The notable study point is the mode-switching between 9914 and 7210 compatibility plus extra FIFO/control registers beyond classic 7210 chips.

## `sources/bpf-next/drivers/gpib/ines/Makefile`
Kbuild fragment compiling `ines_gpib.o` when `CONFIG_GPIB_INES` is enabled. Integration role is straightforward: this is the module entry for the Ines driver family. No behavioral logic.

## `sources/bpf-next/drivers/gpib/ines/ines.h`
Board-private definitions for Ines GPIB hardware: `struct ines_priv`, PCI chip variants, inline port accessors, extended FIFO/counter/monitor registers, and extended AUX/config bits layered on top of `nec7210`. It depends on `nec7210.h`, `gpibP.h`, and PCI-bridge headers. Study note: accelerated transfers are driven by the extra FIFO and transfer-counter registers, not by the base NEC7210 engine alone.

## `sources/bpf-next/drivers/gpib/ines/ines_gpib.c`
Full Ines driver supporting PCI, ISA, and optional PCMCIA boards, with accelerated and unaccelerated `gpib_interface` variants built on `nec7210`; key pieces are `ines_accel_read()`, `ines_accel_write()`, `ines_interrupt()`, `ines_common_pci_attach()`, and `ines_online()`. Dependencies include PCI/PCMCIA core APIs, bridge headers (`plx9050`, `amcc5920`, `quancom_pci`), and the exported `nec7210_*` library. Visible risks: attach error paths frequently leak allocated resources, `ines_pci_detach()` appears to disable interrupts only for some chip cases and the AMCC branch writes a PLX register path, `ines_pci_interface` and `ines_pci_accel_interface` are effectively duplicates, and PCMCIA support uses a single global `curr_dev`, limiting multi-card handling.

## `sources/bpf-next/drivers/gpib/lpvo_usb_gpib/Makefile`
Kbuild fragment compiling `lpvo_usb_gpib.o` under `CONFIG_GPIB_LPVO`. It just wires the USB adapter driver into the build. No additional configuration is expressed here.

## `sources/bpf-next/drivers/gpib/lpvo_usb_gpib/lpvo_usb_gpib.c`
Hybrid USB/GPIB driver for LPVO adapters: one half implements a `gpib_interface` by sending ASCII/framed commands over USB bulk pipes, and the other half embeds a modified USB skeleton/raw-device driver (`struct lpvo`, probe/disconnect, async bulk I/O). Important symbols are `usb_gpib_attach()/read()/write()/command()`, the LPVO command strings, `usb_gpib_init_module()/exit_module()`, and the `_do_read/_do_write` transport helpers. Major visible risks: `lpvo_table` is empty so the driver will not auto-bind without dynamic IDs, many GPIB callbacks are stubs, `usb_gpib_write()` returns a positive length instead of the subsystem’s usual 0/-errno convention, DLE bytes are explicitly not escaped, `lpvo_do_write()` allocates `writesize` bytes but copies `count` bytes, and `mutex_init(&minors_lock)` is called in probe on a global mutex.

## `sources/bpf-next/drivers/gpib/nec7210/Makefile`
Kbuild fragment compiling the shared `nec7210.o` library when `CONFIG_GPIB_NEC7210` is enabled. This file makes the chip-support code available to board drivers rather than describing a board itself. No runtime behavior.

## `sources/bpf-next/drivers/gpib/nec7210/board.h`
Local umbrella header for `nec7210.c`, pulling in core GPIB headers, Linux IO/module/scheduling helpers, and `nec7210.h`. Its role is organizational rather than semantic. Study note: it indicates `nec7210.c` is intended as shared library code, not a standalone board module.

## `sources/bpf-next/drivers/gpib/nec7210/nec7210.c`
Shared implementation of NEC7210-family controller behavior: EOS handling, poll/configure helpers, status tracking, PIO read/write paths, interrupt processing, board reset/online setup, and IO wrapper exports. It integrates tightly with `gpib_board` wait queues/status bits and with board-specific wrappers such as Ines. Visible risks/study points: `nec7210_read()` and `nec7210_write()` clear `DEV_CLEAR_BN` with an inline `// XXX wrong` comment, DMA paths are compiled out by `if (0 /*priv->dma_channel*/)` and contain dead-code quality issues, and correct behavior depends on carefully synchronized state bits (`READ_READY_BN`, `RFD_HOLDOFF_BN`, `BUS_ERROR_BN`) updated by the interrupt handler.

## `sources/bpf-next/drivers/gpib/ni_usb/Makefile`
Kbuild fragment compiling `ni_usb_gpib.o` when `CONFIG_GPIB_NI_USB` is enabled. In this subset it only shows that a separate NI USB driver exists elsewhere. No source behavior is visible here.
