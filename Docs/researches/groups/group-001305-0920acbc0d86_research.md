## `sources/bpf-next/drivers/gpib/cec/cec_gpib.c`
- Purpose: PCI GPIB driver for CEC boards, exposing a `gpib_interface` named `cec_pci` and wiring it into the common GPIB core plus Linux PCI registration.
- Important symbols: `cec_pci_interface` is mostly a thin wrapper over `nec7210_*`; `cec_interrupt()` delegates to `nec7210_interrupt()` under `board->spinlock`; `cec_init()` resets the controller, programs `AUXMR` with `ICR | 8` for an 8 MHz input clock, then brings the board online.
- Device/config selection: hard-coded IDs `CEC_VENDOR_ID 0x12fc`, `CEC_DEV_ID 0x5cec`, `CEC_SUBID 0x9050`; `cec_pci_attach()` uses `gpib_pci_get_device()` plus subsystem-device filtering, then BAR1 for PLX9050 registers and BAR3 for NEC7210 I/O base.
- Integration role: depends on the common core for `gpib_register_driver()`, pseudo IRQ support, and board lifecycle; depends on `nec7210` helpers for nearly all bus semantics; registers a `pci_driver` only to make device IDs visible to PCI core, with probe doing no attach itself.
- Risks: attach error paths leak state in several places visible here (`pci_enable_device`, `pci_request_regions`, IRQ request, pseudo IRQ request`); `cec_generic_attach()` allocates private state but has no local unwind on later failure; `cec_pci_probe()` is a stub, so actual device binding is deferred entirely to the GPIB core’s ioctl-driven attach path.
- Study notes: this is a good example of the repository’s “board-specific transport + generic chip engine” pattern; compare with other `nec7210`-based drivers to see what board-specific work remains after the wrappers.

## `sources/bpf-next/drivers/gpib/common/Makefile`
- Purpose: builds the shared GPIB core object when `CONFIG_GPIB_COMMON` is enabled.
- Important symbols/config: `gpib_common-objs := gpib_os.o iblib.o` splits the core into OS/file-operation glue and higher-level library logic.
- Integration role: every board driver in this subset depends on the exported symbols from this common object.
- Study notes: the split maps cleanly onto API boundaries visible in code: `gpib_os.c` handles device nodes/ioctls/driver registry, while `iblib.c` implements protocol-level operations.

## `sources/bpf-next/drivers/gpib/common/gpib_os.c`
- Purpose: core Linux-side GPIB support layer: character device registration, per-board global state, ioctl dispatch, descriptor tracking, event/status queues, pseudo-IRQ timers, and driver registration.
- Important symbols: `board_array[]` is the global board table; `ib_fops` exposes `.open/.release/.unlocked_ioctl`; `gpib_register_driver()` and `gpib_unregister_driver()` manage `registered_drivers`; `gpib_request_pseudo_irq()` provides timer-driven polling IRQ emulation.
- IOCTL integration: `ibioctl()` is the main policy gate. It serializes on `board->big_gpib_mutex`, special-cases config/offline ioctls, enforces provider module pinning, checks `board->online`, then gates operational ioctls by `locking_pid` for explicit board mutex ownership.
- Data structures: per-file `gpib_file_private` holds descriptor slots and module-ref state; per-open device addresses are reference-counted in `board->device_list` via `gpib_status_queue`; event and status-byte FIFOs are linked-list based with bounded depth and drop markers (`dropped_byte`, `dropped_event`).
- Dependencies: heavy use of helpers declared in `ibsys.h` and implemented in `iblib.c` (`ibrd`, `ibwrt`, `ibcmd`, `ibwait`, `ibonline`, `iboffline`, etc.); also depends on provider callbacks in `board->interface`.
- Risks: many attach/open/close paths assume external discipline. Notable visible sharp edges are mixed lifetime/locking between descriptor table access and long-running I/O, global mutable `board->use_count`, and error unwinds that do not always undo earlier allocations immediately. `open_dev_ioctl()` increments board device reference counts even when `is_board` is set, which may merit checking against intended semantics.
- Study notes: this file defines the repository’s real ABI surface: ioctl structs and status behavior matter more than per-driver internals for userspace compatibility.

## `sources/bpf-next/drivers/gpib/common/iblib.c`
- Purpose: protocol/library layer above board-specific drivers, implementing generic IEEE-488 operations in terms of `board->interface` callbacks plus core timers/status handling.
- Important symbols: `ibcac`, `ibcmd`, `ibgts`, `ibrd`, `ibwrt`, `ibrpp`, `ibpad`, `ibsad`, `ibeos`, `ibsic`, `ibrsc`, `ibsre`, `ibwait`, `general_ibstatus`, `ibonline`, `iboffline`.
- Integration role: this is the main adapter between ioctl-level requests and provider capabilities. It normalizes controller state transitions, timeout handling, autopoll thread behavior, address setup, and wait/status semantics across all hardware backends.
- Dependencies: uses `os_start_timer()/os_remove_timer()` from `gpib_os.c`, queue helpers from the common core, and driver callbacks like `take_control`, `line_status`, `serial_poll_response2`, `t1_delay`.
- Concurrency/model: `ibonline()` allocates board buffers, calls `attach()`, and starts an autospoll kernel thread; `iboffline()` stops the thread then detaches. `ibwait()` intentionally drops `big_gpib_mutex` while sleeping and reconstructs status on wake.
- Risks: timer semantics are operation-scoped but some comments already note that looping callers can effectively extend total timeout beyond a single logical transfer; `ibrpp()` returns `-1` instead of a specific errno on `ibcac` failure; autospoll treats `retval <= 0` as “stuck SRQ”, which conflates no-polled-device results with error.
- Study notes: this file is the best place to learn expected provider contract. If a board driver implements the `gpib_interface` correctly, most bus behavior comes from here.

## `sources/bpf-next/drivers/gpib/common/ibsys.h`
- Purpose: shared internal header for the common core.
- Important symbols: address bounds `MAX_GPIB_PRIMARY_ADDRESS` and `MAX_GPIB_SECONDARY_ADDRESS`; prototypes for board allocation/deallocation, status queue helpers, serial poll helpers, and `autopoll_all_devices()`.
- Dependencies: includes `gpibP.h` plus Linux kernel/timer/I/O headers; serves as the bridge header used by both `gpib_os.c` and `iblib.c`.
- Integration role: exposes only a small internal API surface, suggesting most shared state is expected through `struct gpib_board` and related types from `gpibP.h`.
- Study notes: this header is intentionally narrow; deeper type definitions and ABI structs must live in `gpibP.h`, which is not included in the prompt.

## `sources/bpf-next/drivers/gpib/eastwood/Makefile`
- Purpose: builds the Fluke/Eastwood platform driver when `CONFIG_GPIB_FLUKE` is enabled.
- Important symbols/config: `obj-$(CONFIG_GPIB_FLUKE) += fluke_gpib.o`.
- Integration role: only one compilation unit is exposed for this family; board variants are selected at runtime by different `gpib_interface` registrations inside that unit.
- Study notes: compare with `fmh_gpib`, which uses the same “multiple interface personalities in one object” pattern.

## `sources/bpf-next/drivers/gpib/eastwood/fluke_gpib.c`
- Purpose: GPIB driver for Fluke CDA hardware built around a CB7210-like core plus PL330 DMA, with three runtime personalities: `fluke_unaccel`, `fluke_hybrid`, and `fluke`.
- Important symbols: most standard operations are thin `nec7210_*` wrappers; accelerated paths are `fluke_accel_write()` and `fluke_accel_read()` using DMA and board-specific wait conditions; `fluke_gpib_internal_interrupt()` merges custom page-0 interrupt status with generic `nec7210` interrupt handling.
- Hardware specifics: paged MMIO access via `fluke_paged_read_byte()`/`write_byte()`; custom bus-status decoding from `BUS_STATUS`; `fluke_t1_delay()` toggles `AUX_HI_SPEED`/`AUX_LO_SPEED`; `return_to_local()` depends on undocumented `AUX_RTL2`.
- Integration role: attaches through a `platform_driver` matched by OF compatible `flk,fgpib-4.0`; resources 0/1/2 are GPIB MMIO, DMA port, and write-transfer counter; it also requests a pseudo IRQ to poll ATN/IFC-related state not covered by physical IRQs.
- DMA/read-write model: transfer setup disables relevant NEC7210 interrupts, enables DMA bits in `IMR2`, waits on `board->wait`, then re-enables interrupt bits in DMA callback. Hybrid mode disables DMA reads due to documented corruption risk.
- Risks: several visible attach failure paths do not unwind prior `request_mem_region()`/`ioremap()`/IRQ state locally; `fluke_allocate_private()` leaks `board->private_data` if DMA buffer allocation fails; DMA paths assume controller/channel behavior like `dmaengine_pause()` support and may return generic `-EFAULT` on residue sanity checks.
- Study notes: this file is rich in board-specific handshake reasoning. The comments around SGNS/SIDS, holdoff, and end-byte timing explain the hardware contract better than the generic core does.

## `sources/bpf-next/drivers/gpib/eastwood/fluke_gpib.h`
- Purpose: private header for the Fluke CB7210-based backend.
- Important symbols: `struct fluke_priv` extends `nec7210_priv` with MMIO resources, DMA channel, DMA buffer, and write-counter mapping; register/page enums define custom paged register access.
- Hardware definitions: `DATA_IN_STATUS` repurposes bit 7 of address register 0; `BUS_STATUS` bit enums decode inverted line state; `AUX_RTL2`, `AUX_NBAF`, `AUX_LO_SPEED`, `AUX_HI_SPEED` are board-specific/extended aux commands.
- Integration role: inline helpers provide the only safe access path to paged registers, using `register_page_lock` from `nec7210_priv`.
- Risks: accessors rely on exact page-in side effects, including “chip auto clears the page after a read”; misuse without the lock would corrupt register selection state.
- Study notes: the header shows why the `.c` file can reuse the generic NEC7210 engine: the main differences are register transport, custom status bits, and DMA side channels.

## `sources/bpf-next/drivers/gpib/fmh_gpib/Makefile`
- Purpose: builds the `fmh_gpib` driver object when `CONFIG_GPIB_FMH` is enabled.
- Important symbols/config: `obj-$(CONFIG_GPIB_FMH) += fmh_gpib.o`.
- Integration role: a single object implements both platform and PCI variants plus accelerated and unaccelerated modes.
- Study notes: unlike simpler drivers, runtime interface choice is central here, not Kbuild-level object selection.

## `sources/bpf-next/drivers/gpib/fmh_gpib/fmh_gpib.c`
- Purpose: driver for `fmh_gpib_core` hardware, supporting platform and prototype PCI transports, with multiple interface variants (`fmh_gpib_unaccel`, `fmh_gpib`, `fmh_gpib_pci`, `fmh_gpib_pci_unaccel`).
- Important symbols: standard bus ops mostly delegate to `nec7210_*`; custom pieces are FIFO/DMA accelerated reads/writes, `fmh_gpib_local_parallel_poll_mode()`, `fmh_gpib_serial_poll_response2()`, and interrupt handling in `fmh_gpib_internal_interrupt()`.
- Hardware model: extends the NEC7210 register set with extra status and FIFO registers; platform attach finds devices via `driver_find_device()` and OF compatible `fmhess,fmh_gpib_core`; PCI attach uses placeholder vendor/device IDs and can operate with or without FIFO MMIO support.
- Integration role: combines three transfer strategies. Pure unaccelerated uses generic NEC7210 byte I/O; accelerated platform mode uses DMA via a named slave channel `"rxtx"`; PCI “accelerated” mode here uses FIFO interrupt-driven transfers rather than DMA engine.
- Concurrency/status: IRQ path updates `READ_READY_BN`, `WRITE_READY_BN`, `COMMAND_READY_BN`, `RFD_HOLDOFF_BN`, and `RECEIVED_END_BN`, then wakes `board->wait`; many transfer paths depend on these bits plus FIFO status to drive blocking waits.
- Risks: attach error handling again appears partial for region/map/IRQ acquisition; `fmh_gpib_pci_attach_impl()` stores `board->dev = &pci_device->dev` but only drops the PCI ref on detach, so failures before detach can leak references; prototype PCI IDs are intentionally bogus and need patching for real hardware.
- Study notes: this is the most feature-rich backend in the subset and a good reference for how the core accommodates provider-specific capabilities such as `serial_poll_response2` and local parallel-poll mode.

## `sources/bpf-next/drivers/gpib/fmh_gpib/fmh_gpib.h`
- Purpose: private header for `fmh_gpib_core` hardware definitions and helpers.
- Important symbols: `struct fmh_priv` carries NEC7210 state plus DMA/FIFO resources and capability flags; `fifos_read()`/`fifos_write()` abstract 16-bit FIFO register access; `fmh_gpib_half_fifo_size()` derives the interrupt batching size from hardware burst length.
- Hardware/config definitions: placeholder PCI IDs `BOGUS_PCI_VENDOR_ID_FLUKE` / `BOGUS_PCI_DEVICE_ID_FLUKE_BLADERUNNER`; extended status register bits, FIFO register layout, FIFO status/control masks, and aux commands such as `AUX_RFD_HOLDOFF_ASAP`, `AUX_REQT`, `AUX_REQF`.
- Integration role: enables the `.c` file to share one codebase across platform and PCI transports, only varying MMIO base/offset setup.
- Risks: `static const int gpib_control_status_pci_resource_index;` is zero-initialized by C, which is legal but easy to miss; real hardware integration depends on external patching of bogus PCI IDs.
- Study notes: this header is the quickest map of what is custom versus inherited from NEC7210: extra registers, FIFO path, and custom aux/status semantics.

## `sources/bpf-next/drivers/gpib/gpio/Makefile`
- Purpose: builds the GPIO bit-banged GPIB driver when `CONFIG_GPIB_GPIO` is enabled.
- Important symbols/config: `obj-$(CONFIG_GPIB_GPIO) += gpib_bitbang.o`.
- Integration role: this backend is materially different from the NEC7210/TMS9914 families because it implements bus protocol in software rather than wrapping a controller chip.
- Study notes: expect more state-machine logic and GPIO/IRQ plumbing than chip-register abstractions.

## `sources/bpf-next/drivers/gpib/gpio/gpib_bitbang.c`
- Purpose: Raspberry Pi–oriented software GPIB master using GPIO lines and IRQ-driven handshake sequencing instead of a dedicated GPIB controller chip.
- Important symbols: `struct bb_priv` holds handshake state, EOS config, buffers, IRQ numbers, and listener/talker state; `bb_read()`/`bb_write()` coordinate transfers with `bb_DAV_interrupt()`, `bb_NRFD_interrupt()`, and `bb_NDAC_interrupt()`; `bb_interface` registers the provider.
- Configuration: module params `sn7516x_used`, `pin_map`, and `debug`; pin maps support `"elektronomikon"`, `"gpib4pi-1.1"`, and `"yoga"`; GPIO lookup tables target BCM27xx naming differences.
- Integration role: implements the same `gpib_interface` contract as hardware controllers, so the common core can use it transparently for addressing, reads/writes, EOS, status polling, and controller state changes.
- Limitations visible in comments/code: master-only bias, no real parallel poll support, no return-to-local behavior, no non-master device-mode implementation, and platform assumptions around Raspberry Pi GPIO naming.
- Risks: heavy use of global mutable GPIO descriptor arrays and `gpios_vector`; interrupt mode is changed dynamically via `irq_set_irq_type`, which is timing-sensitive; state is spread across GPIO levels, `board->status`, and `bb_priv` booleans, so recovery from missed/out-of-order IRQs is fragile and mostly logged rather than corrected.
- Study notes: this file is the clearest software-only expression of IEEE-488 handshake behavior in the subset. The comments and phase tracking are useful for understanding the protocol independently of controller silicon.

## `sources/bpf-next/drivers/gpib/hp_82335/Makefile`
- Purpose: builds the HP 82335 driver when `CONFIG_GPIB_HP82335` is enabled.
- Important symbols/config: `obj-$(CONFIG_GPIB_HP82335) += hp82335.o`.
- Integration role: this is a single-driver object for one TMS9914-based board family.
- Study notes: unlike the NEC7210-derived backends, this family routes through the `tms9914` helper layer.

## `sources/bpf-next/drivers/gpib/hp_82335/hp82335.c`
- Purpose: driver for HP 82335 interface cards, implemented as a board-specific transport/configuration layer around generic `tms9914_*` operations.
- Important symbols: `hp82335_interface` exports the provider; nearly all bus operations are thin wrappers around `tms9914_*`; `hp82335_read_byte()`/`write_byte()` translate TMS9914 register numbers into HP82335 MMIO offsets via `tms9914_to_hp82335_offset()`.
- Attach/config path: validates `config->ibbase` against a fixed ROM-window list, maps the “upper” MMIO region at `ibbase + hp82335_rom_size`, requests `config->ibirq`, resets the TMS9914, clears interrupt latch, enables interrupts through `HPREG_CCR`, and calls `tms9914_online()`.
- Integration role: depends on common-core attach/online flow and on the unseen `tms9914` library for actual protocol behavior; exposes `line_status` and `t1_delay`, unlike some simpler board wrappers.
- Risks: attach failure paths do not visibly free all prior resources before returning; base-address validation is rigid legacy ISA-style decoding, so misconfiguration fails hard; the file comment notes missing ATN interrupt handling/recovery work.
- Study notes: structurally this is the TMS9914 counterpart to `cec_gpib.c`: small board shim, generic chip engine underneath.

## `sources/bpf-next/drivers/gpib/hp_82335/hp82335.h`
- Purpose: private definitions for the HP 82335 backend.
- Important symbols: `struct hp82335_priv` embeds `tms9914_priv` plus IRQ and raw base tracking; constants define ROM/MMIO sizes and HP-specific register offsets.
- Hardware/config definitions: `HPREG_INTR_CLEAR`, `HPREG_CCR`, and related `ccr_bits`/`csr_bits` describe the extra board control/status logic around the TMS9914 core, including DMA/intr/system-controller control bits.
- Integration role: minimal shim header; most behavior is expected from `tms9914.h` and `gpibP.h`.
- Study notes: the header makes clear that board-specific logic is mostly in address decoding and interrupt latch/control, not in bus semantics.

## `sources/bpf-next/drivers/gpib/hp_82341/Makefile`
- Purpose: enables compilation of the HP 82341 driver when `CONFIG_GPIB_HP82341` is selected.
- Important symbols/config: `obj-$(CONFIG_GPIB_HP82341) += hp_82341.o`.
- Integration role: only the build hook is visible here; implementation details are outside the prompt.
- Study notes: this file only confirms that `hp_82341.o` is another independently built backend in the same subsystem.
