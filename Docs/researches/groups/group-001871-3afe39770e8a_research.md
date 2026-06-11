## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dev.c`
Purpose: main Intel THC device-control layer. It creates the MMIO-backed `regmap`, clears/reset hardware state, exposes PIO accessors, configures interrupts/LTR/port mode, programs SPI/I2C transport settings, and handles THC interrupt decoding.

Important symbols/configuration: `thc_dev_init()`, `thc_clear_state()`, PIO helpers (`prepare_pio()`, `pio_start()`, `pio_wait()`, `pio_complete()`), exported TIC PIO APIs, `thc_interrupt_config()`, `thc_interrupt_handler()`, `thc_port_select()`, `thc_spi_*_config()`, I2C sub-IP helpers, and I2C Rx tuning (`thc_i2c_set_rx_max_size()`, `thc_i2c_set_rx_int_delay()`).

Dependencies: Linux `regmap`, MMIO accessors, wait queues, mutexes, bitfield helpers, and register/bit definitions from [`intel-thc-hw.h`](#) plus DMA context from [`intel-thc-dma.c`](#). It also depends on `struct thc_device` from [`intel-thc-dev.h`](#).

Integration role: this is the central hardware-facing API exported under namespace `INTEL_THC`; higher-level THC HID transport code will use it to select SPI/I2C mode, move data via PIO or DMA, manage power/LTR, and translate IRQs into driver-level interrupt flags.

Risks: `thc_clear_state()` resets `THC_M_PRT_SWINT_CNT_1_OFFSET` twice and never touches `THC_M_PRT_SWINT_CNT_2_OFFSET`, which looks like a likely copy/paste bug. `thc_i2c_subip_init()` allocates `dev->i2c_subip_regs` with `sizeof(i2c_subip_regs)`, which is correct only because `i2c_subip_regs` is a file-scope array; refactoring that symbol could silently break sizing. `thc_interrupt_handler()` returns early on several interrupt classes, so callers must not assume all pending sources are drained in one pass.

Study notes: the PIO path is serialized with `thc_bus_lock` and uses SW sequencing registers; DMA completion and PIO completion are intentionally separate interrupt classes. SPI frequency programming includes hardware-specific “half divider” and clock inversion quirks. I2C sub-IP access is tunneled through THC PIO opcodes, not direct MMIO to the I2C block.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dev.h`
Purpose: public device-layer header for Intel THC, defining `struct thc_device`, interrupt enums, port enums, and exported device-control APIs.

Important symbols/configuration: `enum thc_port_type`, `enum thc_int_type`, `struct thc_device`, and declarations for PIO, interrupt, LTR, SPI, I2C sub-IP, and I2C Rx tuning helpers.

Dependencies: pulls in DMA definitions from [`intel-thc-dma.h`](#) and wake-on-touch state from [`intel-thc-wot.h`](#); also depends on core kernel types such as `struct regmap`, `struct mutex`, and wait queues.

Integration role: shared contract between THC hardware code and any higher-level touch/HID transport code. `struct thc_device` is the anchor object carrying hardware state, DMA state, wake state, and feature toggles.

Risks: `struct thc_device` mixes hardware state, DMA runtime state, suspend/restore scratch state, and feature flags in one object, so sequencing bugs can surface if callers use partially initialized instances. The header exposes mutable fields like `port_type` and `perf_limit` indirectly through APIs but does not enforce invariants itself.

Study notes: the comments are useful because they document intended semantics for wait queues and I2C feature flags; follow them when tracing IRQ-to-wakeup flows or suspend/resume save-restore paths.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dma.c`
Purpose: DMA engine implementation for Intel THC. It allocates PRD tables and SG lists, configures RX/TX/SW DMA engines, reads received frames back from PRD-backed buffers, and performs TXDMA/SWDMA transactions.

Important symbols/configuration: initialization via `thc_dma_init()`, sizing via `thc_dma_set_max_packet_sizes()`, memory lifecycle (`thc_dma_allocate()`, `thc_dma_release()`), hardware programming (`thc_dma_configure()`, `thc_dma_unconfigure()`), receive path (`thc_rxdma_read()`), software-triggered DMA read (`thc_swdma_read()`), and transmit path (`thc_dma_write()`).

Dependencies: uses SG/DMA mapping APIs, wait queues and mutexes from `struct thc_device`, register programming from [`intel-thc-hw.h`](#), and data structure definitions from [`intel-thc-dma.h`](#). Calls back into device-layer helpers like `thc_interrupt_quiesce()` and I2C Rx feature toggles.

Integration role: this is the performance data path behind THC bulk input/output. RXDMA2 is explicitly started during configure and appears to be the main HID-data channel; SWDMA temporarily pauses RXDMAs and reuses hardware for transactional read sequences.

Risks: `setup_dma_buffers()` allocates incrementally but does not locally unwind partially allocated channel state on a mid-loop failure; cleanup relies on higher-level release logic. `thc_dma_write()` restores interrupt quiesce state only on the error path if it quiesced for `perf_limit`; on success it leaves quiesce management to prior hardware state assumptions. Pointer-wrap logic (`THC_POINTER_WRAPAROUND`, odd/even wrap values) is hardware-specific and easy to misuse if channel depth changes.

Study notes: PRD tables mirror SG lists, then are rewritten after each consumed RX buffer to “refill” descriptors. SWDMA is the most sequencing-sensitive path: it quiesces device interrupts, pauses RXDMA, disables I2C Rx size/delay features temporarily, performs SWDMA, restores feature bits, restarts RXDMA2, and unquiesces.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dma.h`
Purpose: DMA data-model header for Intel THC. It defines DMA channels, PRD entry/table layout, per-channel configuration, global DMA context, constants, and exported DMA APIs.

Important symbols/configuration: `enum thc_dma_channel`, `struct thc_prd_entry`, `struct thc_prd_table`, `struct thc_dma_configuration`, `struct thc_dma_context`, `PRD_ENTRIES_NUM`, `PRD_TABLES_NUM`, pointer wrap constants, and default pause-poll timing.

Dependencies: core DMA/kernel types and forward declaration of `struct thc_device`.

Integration role: describes the ABI between the generic THC device layer and DMA implementation. It also captures hardware assumptions: 1KB-aligned addresses, 54-bit destination addresses, 4KB SG granularity, 16 PRD entries/table, 16 tables for RX channels.

Risks: the PRD bitfield layout depends on compiler/kernel bitfield rules for `u64`; in-kernel code accepts that, but it is still an ABI-sensitive representation. The comments note hardware can support more PRD entries/tables than the driver allocates, so throughput/latency tuning is capped by driver policy, not hardware maximum.

Study notes: `is_enabled` is inferred from nonzero max-packet-size configuration, not from an explicit enable API. `rx_max_size_en` and `rx_int_delay_en` in `thc_dma_context` are temporary SWDMA bookkeeping flags, not steady-state feature ownership.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-hw.h`
Purpose: hardware definition header for Intel THC. It provides MMIO register offsets, bit masks, field layouts, timing constants, opcode enums, SPI/I2C mode enums, and LTR-related constants.

Important symbols/configuration: all `THC_M_PRT_*` and `THC_M_CMN_*` register definitions, interrupt status/enable bits, PIO opcodes in `enum thc_pio_opcode`, SPI I/O mode and divider enums, I2C sub-IP register map, and timeout constants like `THC_PIO_DONE_TIMEOUT_US`.

Dependencies: only kernel `bits.h`; this file is the shared hardware contract consumed by both device and DMA code.

Integration role: central source of truth for bitfield packing/unpacking with `FIELD_PREP()`/`FIELD_GET()`. Any THC behavior analysis depends on this file because the C implementation is mostly sequences of register writes defined here.

Risks: many fields are overloaded into reused registers, especially `THC_M_PRT_SPI_ICRRD_OPCODE_OFFSET`, which serves both SPI opcode programming and I2C Rx feature control in the implementation. Misreading those dual-purpose fields would lead to incorrect interpretation of configuration paths.

Study notes: the comments are unusually valuable for hardware semantics, especially SPI divider behavior, interrupt-cause formatting for HIDSPI, and PRD address shifting. Keep the offset split in mind: “common” regs include `0x10..0x14`, while port/MMIO regs start at `0x1000`.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-wot.c`
Purpose: optional Wake-on-Touch setup/teardown using ACPI GPIO wake resources.

Important symbols/configuration: `thc_wot_config()` and `thc_wot_unconfig()`. The code manually registers ACPI GPIO mappings, resolves `"wake-on-touch"` IRQ resources, checks wakeability, and installs/removes a dedicated wake IRQ.

Dependencies: ACPI companion device APIs, PM wake IRQ helpers, and `struct thc_wot` embedded in `struct thc_device`.

Integration role: non-critical add-on around the main THC device. It does not affect core data transfer and intentionally degrades to warnings/no-op if ACPI resources are absent or unusable.

Risks: resource setup is intentionally best-effort and not reference-counted beyond device lifetime; repeated config/unconfig sequencing would need to match caller behavior. Because `_DSD` is absent and the mapping is injected manually, naming mismatches in platform ACPI data would silently disable wake support.

Study notes: the function comment explains the ACPI model mismatch clearly. This file is about platform wake plumbing, not touch transport logic.

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-wot.h`
Purpose: small header for THC wake-on-touch state and APIs.

Important symbols/configuration: `struct thc_wot` with `gpio_irq` and `gpio_irq_wakeable`, plus declarations for `thc_wot_config()` / `thc_wot_unconfig()`.

Dependencies: basic types, GPIO consumer header, forward declaration of `struct thc_device`.

Integration role: lets the THC device object carry wake-related state without coupling the main device header to ACPI internals.

Risks: minimal; semantics are simple, but the comment typo “workable” should be read as wake-capable.

Study notes: this is purely bookkeeping; the behavior lives in [`intel-thc-wot.c`](#).

## `sources/bpf-next/drivers/hid/surface-hid/Kconfig`
Purpose: build-time configuration for Surface System Aggregator Module HID transport drivers.

Important symbols/configuration: `SURFACE_HID`, `SURFACE_KBD`, and hidden/common `SURFACE_HID_CORE`. `SURFACE_HID` depends on `SURFACE_AGGREGATOR_REGISTRY`; `SURFACE_KBD` only selects the core.

Dependencies: Kconfig dependencies on Surface Aggregator subsystems.

Integration role: splits modern SSAM-integrated HID transport (`surface_hid`) from legacy keyboard transport (`surface_kbd`) while sharing a common core object.

Risks: `SURFACE_KBD` lacks the explicit dependency on `SURFACE_AGGREGATOR_REGISTRY` seen for `SURFACE_HID`; that may be intentional because it uses a platform device binding path instead of registry-driven SSAM devices.

Study notes: the help text documents the product split well: newer devices use generic HID transport, Surface Laptop 1/2 keyboard uses the legacy KBD transport.

## `sources/bpf-next/drivers/hid/surface-hid/Makefile`
Purpose: object wiring for the Surface HID transport drivers.

Important symbols/configuration: `surface_hid_core.o` under `CONFIG_SURFACE_HID_CORE`, `surface_hid.o` under `CONFIG_SURFACE_HID`, and `surface_kbd.o` under `CONFIG_SURFACE_KBD`.

Dependencies: direct mapping from Kconfig symbols to compilation units.

Integration role: shows the intended layering: both transport-specific drivers depend on the shared core object.

Risks: none beyond standard object selection.

Study notes: useful for confirming that `surface_hid_core` is not standalone user-selectable even though it builds as a tristate.

## `sources/bpf-next/drivers/hid/surface-hid/surface_hid.c`
Purpose: SSAM transport driver for generic Surface HID devices on newer models. It implements descriptor/report RPCs over SSAM and forwards input events into the HID core.

Important symbols/configuration: `struct surface_hid_buffer_slice`, command IDs in `enum surface_hid_cid`, descriptor fetcher `ssam_hid_get_descriptor()`, raw report helpers, event callback `ssam_hid_event_fn()`, and driver probe/remove.

Dependencies: SSAM controller/device APIs plus shared abstractions from [`surface_hid_core.h`](#). It relies on `ssam_retry()` request helpers and `hid_input_report()`.

Integration role: transport-specific backend plugged into `surface_hid_device_add()`. Probe populates `surface_hid_device.ops`, notifier routing, and SSAM identity, then delegates HID registration to the common core.

Risks: descriptor fetching is chunked with a fixed 0x76 payload because that matches Windows behavior; if firmware changes slice sizing expectations, this path is sensitive. `ssam_hid_set_raw_report()` overwrites `buf[0]` with the report ID, so callers must provide a writable buffer with report ID space reserved.

Study notes: the buffer-slice protocol is the key detail here. The loop updates `offset`/`length` from firmware-provided values and explicitly rejects out-of-range responses with `-EPROTO`.

## `sources/bpf-next/drivers/hid/surface-hid/surface_hid_core.c`
Purpose: common HID-layer glue for Surface SSAM transports. It validates descriptors, allocates/registers `hid_device`, implements the `hid_ll_driver`, and provides PM helpers.

Important symbols/configuration: `surface_hid_load_hid_descriptor()`, `surface_hid_load_device_attributes()`, HID ll-driver callbacks (`surface_hid_start/stop/parse/raw_request`), `surface_hid_device_add()`, `surface_hid_device_destroy()`, and `surface_hid_pm_ops`.

Dependencies: generic HID core, SSAM controller notifier APIs, and data contracts from [`surface_hid_core.h`](#).

Integration role: shared registration path for both generic Surface HID and legacy Surface keyboard drivers. Transport backends only need to supply descriptor/report ops and event notifier wiring.

Risks: `surface_hid_raw_request()` supports only output-report set and feature-report get/set; other HID request combinations return `-EIO`, so unsupported report types must be handled by upper layers. Hot-remove checks are scattered across descriptor/report paths and must stay consistent with SSAM device lifetimes.

Study notes: the descriptor sanity checks are strict and a good starting point for debugging firmware mismatches. PM methods simply proxy to generic HID suspend/resume/reset_resume helpers.

## `sources/bpf-next/drivers/hid/surface-hid/surface_hid_core.h`
Purpose: shared type/ABI header for Surface SSAM HID transports.

Important symbols/configuration: descriptor entry enum, packed `struct surface_hid_descriptor`, packed `struct surface_hid_attributes`, ops vtable `struct surface_hid_device_ops`, runtime object `struct surface_hid_device`, and exported core APIs/PM ops.

Dependencies: generic HID, PM, SSAM controller/device types.

Integration role: formalizes the split between transport-specific command/event logic and common HID registration logic.

Risks: descriptor structs are packed and size-asserted, so firmware protocol changes would require explicit structure updates. `_unknown[22]` in `surface_hid_attributes` documents incomplete protocol knowledge.

Study notes: the core expects exactly one report descriptor and a 32-byte attributes block; those invariants are enforced in code.

## `sources/bpf-next/drivers/hid/surface-hid/surface_kbd.c`
Purpose: legacy Surface keyboard transport over SSAM/platform-device path for Surface Laptop 1/2.

Important symbols/configuration: keyboard-specific command IDs in `enum surface_kbd_cid`, descriptor and feature-report RPC helpers, event filter `ssam_kbd_is_input_event()`, notifier callback `ssam_kbd_event_fn()`, caps-lock LED extraction `skbd_get_caps_led_value()`, and probe/remove.

Dependencies: platform device framework, SSAM controller client binding, shared core from [`surface_hid_core.h`](#), and HID helpers like `hidinput_get_led_field()`/`hid_field_extract()`.

Integration role: another transport backend for `surface_hid_device_add()`, but unlike `surface_hid.c` it binds through ACPI/platform-device and uses a fixed SSAM UID for the integrated keyboard.

Risks: output-report support is intentionally limited to Caps Lock LED updates; other output reports return `-EIO`. Feature-report support assumes a single fixed-size 7-byte report and rejects anything smaller or with mismatched report ID.

Study notes: event filtering manually checks UID fields because registry/device target categories do not align here. That manual matching is essential to understanding why this driver does not use the same notifier setup semantics as `surface_hid.c`.

## `sources/bpf-next/drivers/hid/uhid.c`
Purpose: user-space HID transport bridge exposed as `/dev/uhid`. It lets userspace create virtual HID devices, feed input reports, receive lifecycle/output events, and handle synchronous GET_REPORT/SET_REPORT round-trips.

Important symbols/configuration: `struct uhid_device`, output ring buffer (`head/tail/outq`), blocking report state (`report_lock`, `report_wait`, `report_running`), worker-based `uhid_device_add_worker()`, HID ll-driver callbacks, compat event unmarshalling, create/destroy/input/report-reply handlers, and character-device file operations.

Dependencies: miscdevice, HID core, input core, wait queues, spinlocks, credentials, compat syscalls, and `linux/uhid.h` event ABI.

Integration role: kernel endpoint for user-space emulated HID devices. The HID core sees a normal `hid_device`; userspace speaks the UHID event protocol over the character device.

Risks: queue depth is fixed at `UHID_BUFSIZE` 32 and overflow drops events with a warning. `UHID_CREATE` is explicitly blocked when credentials differ from `current_cred()` to prevent unsafe dereference of user pointers from privileged contexts. `uhid_char_release()` unconditionally calls `uhid_dev_destroy(uhid)` even when no device was created; that works only if the destroy path tolerates null state.

Study notes: `running` is set before `hid_add_device()` completes so probing drivers can already interact with userspace; failure clears it asynchronously. GET/SET_REPORT handling is serialized via `report_lock` and matched by `(type,id)` to avoid waking the wrong waiter.

## `sources/bpf-next/drivers/hid/usbhid/Kconfig`
Purpose: build-time configuration for the USB HID transport stack and optional hiddev / boot-protocol fallback drivers.

Important symbols/configuration: `USB_HID`, `HID_PID`, `USB_HIDDEV`, `USB_KBD`, and `USB_MOUSE`.

Dependencies: USB, HID, INPUT, and EXPERT gating for boot-protocol-only drivers.

Integration role: selects the generic `usbhid` transport by default and provides optional legacy/simple boot-protocol alternatives plus hiddev and PID force-feedback support.

Risks: `USB_KBD`/`USB_MOUSE` are only available when `USB_HID!=y`, preventing simultaneous generic and boot-protocol transport binding.

Study notes: the help text clarifies that `USB_HID` is the normal path and boot-protocol drivers are exceptional, mostly embedded/simplified use cases.

## `sources/bpf-next/drivers/hid/usbhid/Makefile`
Purpose: object composition for the USB HID subsystem.

Important symbols/configuration: `usbhid-y := hid-core.o`, optional `hiddev.o` and `hid-pidff.o`, plus standalone `usbkbd.o` and `usbmouse.o`.

Dependencies: direct mapping from Kconfig symbols to transport/feature objects.

Integration role: shows that `hid-core.c` is the core of the `usbhid` module and that hiddev/PID support extend that same module rather than separate transports.

Risks: none beyond standard build wiring.

Study notes: useful for understanding that `hid-core.c` owns module init/exit for `usbhid`.

## `sources/bpf-next/drivers/hid/usbhid/hid-core.c`
Purpose: full USB HID transport implementation. It parses HID descriptors, allocates URBs/buffers, manages interrupt/control/output queues, handles suspend/resume/reset, exposes HID low-level ops, and registers the USB driver.

Important symbols/configuration: module params (`mousepoll`, `jspoll`, `kbpoll`, `ignoreled`, `quirks`), URB lifecycle helpers (`hid_start_in()`, `hid_submit_out()`, `hid_submit_ctrl()`), completion/error paths (`hid_irq_in()`, `hid_irq_out()`, `hid_ctrl()`, `hid_io_error()`), queue restart logic, descriptor parsing `usbhid_parse()`, device lifecycle (`usbhid_probe()`, `usbhid_disconnect()`), power management, and exported `hid_is_usb()`.

Dependencies: USB core, HID core, hiddev/hidraw hooks, PID FF init, autosuspend APIs, timers/workqueues, and `usbhid.h` private structures not shown here.

Integration role: canonical HID transport for USB interfaces with HID class descriptors. It bridges USB interrupt/control transfers to the generic HID parser and report model.

Risks: queueing and autosuspend interactions are intricate; both output and control paths unlink timed-out URBs under lock-dropping sections to avoid deadlocks. `usbhid_parse()` tolerates malformed HID descriptor counts by rewriting `bNumDescriptors` based on length, which is pragmatic but hides some firmware bugs. Resume path ignores the return value from `hid_resume_common()` and always returns `0`, so failures are logged/debugged rather than propagated.

Study notes: the file is organized around transport state machines, not just probe/remove. For reading flow, start with `usb_hid_driver`, then `usbhid_probe()`, `usbhid_parse()`, `usbhid_start()`, input/output URB handlers, and finally suspend/reset logic. The module parameters materially alter runtime behavior, especially polling interval overrides and LED-based autosuspend behavior.
