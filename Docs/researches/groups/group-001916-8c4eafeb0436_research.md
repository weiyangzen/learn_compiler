## `sources/bpf-next/drivers/i2c/busses/i2c-tiny-usb.c`
- Purpose: USB-to-I2C bridge driver for the `i2c-tiny-usb` adapter, exposing it as a Linux `i2c_adapter` via vendor-specific USB control messages.
- Important symbols/config: firmware command IDs (`CMD_*`), status codes (`STATUS_*`), module param `delay` controlling bit-bang timing, `usb_algorithm`, and `usb_quirks` with `I2C_AQ_NO_ZERO_LEN_READ`.
- Dependencies: Linux USB core (`usb_control_msg`, USB ID table) and I2C core (`i2c_add_adapter`, `i2c_algorithm`); driver state is `struct i2c_tiny_usb`.
- Integration role: `probe()` validates interface class, configures adapter metadata, sends `CMD_SET_DELAY`, and registers an adapter tied to the USB device; `disconnect()` tears it down.
- Risks: `usb_read()` copies `len` bytes from the temporary DMA buffer to caller output regardless of short transfer length; `probe()` ignores the return value of `i2c_add_adapter()`; status handling only treats `STATUS_ADDRESS_NAK` specially.
- Study notes: transfer flow is per-message `usb_read`/`usb_write` followed by `CMD_GET_STATUS`; repeated START/STOP is encoded by setting `CMD_I2C_IO_BEGIN/END` on the first/last message.

## `sources/bpf-next/drivers/i2c/busses/i2c-uniphier-f.c`
- Purpose: FIFO-capable Socionext UniPhier I2C master driver using interrupts, explicit FIFO management, and bus recovery support.
- Important symbols/config: large register map (`UNIPHIER_FI2C_*`), interrupt groups (`UNIPHIER_FI2C_INT_FAULTS`, `UNIPHIER_FI2C_INT_STOP`), transfer flags (`RD`, `STOP`, `MANUAL_NACK`, `BYTE_WISE`, `DEFER_STOP_COMP`), and `UNIPHIER_FI2C_FIFO_SIZE = 8`.
- Dependencies: platform device/MMIO/IRQ/clock subsystems, OF `clock-frequency`, I2C core/recovery helpers, and `readl_poll_timeout()` for deferred STOP completion.
- Integration role: `probe()` maps registers, enables clock, derives timing from `clk_rate / bus_speed`, initializes hardware, requests IRQ, and registers the adapter; PM suspend/resume toggles the clock and reinitializes HW.
- Risks: read-path complexity is high because of a documented hardware bug on read NAK after address phase; correctness depends on careful `enabled_irqs` and `flags` updates under spinlock.
- Study notes: TX and RX are split into `*_init()` helpers, IRQ handler drives FIFO refill/drain and completion, and recovery uses controller reset plus generic SCL recovery via bus monitor pins.

## `sources/bpf-next/drivers/i2c/busses/i2c-uniphier.c`
- Purpose: Older/non-FIFO UniPhier I2C master driver using byte-by-byte interrupt-driven transfers.
- Important symbols/config: small register map (`UNIPHIER_I2C_*`), `uniphier_i2c_xfer_byte()` as the core primitive, `uniphier_i2c_bus_recovery_info`, and timing setup in `uniphier_i2c_hw_init()`.
- Dependencies: platform/MMIO/IRQ/clock, OF `clock-frequency`, I2C recovery helpers, and completion-based wait logic.
- Integration role: adapter operations iterate messages, choose STOP based on last-message or `I2C_M_STOP`, and rely on `i2c_recover_bus()` after timeout or failed STOP.
- Risks: the IRQ handler intentionally avoids touching registers because interrupts are edge-triggered; any missed completion or unexpected hardware behavior can strand the transfer until timeout/recovery.
- Study notes: unlike `i2c-uniphier-f.c`, this driver pushes one byte at a time and interprets status bits after each completion; repeated-start sequencing is implicit across message loop iterations.

## `sources/bpf-next/drivers/i2c/busses/i2c-usbio.c`
- Purpose: Intel USBIO I2C auxiliary-bus driver that tunnels I2C transactions through a USBIO transport layer.
- Important symbols/config: `struct usbio_i2c`, ACPI HID table, supported speed table `usbio_i2c_speeds[]`, chunking helpers for large reads/writes, and adapter quirks disallowing zero-length and repeated-start operations.
- Dependencies: auxiliary bus, ACPI speed discovery (`i2c_acpi_find_bus_speed()`), external USBIO API (`usbio_bulk_msg`, `usbio_acquire/release`, `usbio_get_quirks`, `usbio_get_txrxbuf_len`), and USBIO packet structs from `linux/usb/usbio.h`.
- Integration role: `probe()` binds ACPI IDs, queries transport capabilities and quirks, allocates a shared request buffer, clamps speed to bus capability, and registers an I2C adapter named from `USBIO_I2C_CLIENT` and bus id.
- Risks: multi-message transfers always wrap with `INIT`/`UNINIT` and advertise `I2C_AQ_NO_REP_START`, so combined transactions are intentionally constrained; chunked write behavior varies based on `USBIO_QUIRK_I2C_USE_CHUNK_LEN`.
- Study notes: `usbio_i2c_xfer()` serializes at the USBIO layer, initializes the bus once for the first message address, executes each message individually, then uninitializes regardless of read/write direction.

## `sources/bpf-next/drivers/i2c/busses/i2c-versatile.c`
- Purpose: Minimal ARM Versatile platform I2C driver implemented via the generic `i2c-algo-bit` bit-banging framework.
- Important symbols/config: simple register interface (`I2C_CONTROL`, `I2C_CONTROLS`, `I2C_CONTROLC`), GPIO-like `SCL`/`SDA` bits, and static `i2c_versatile_algo` with `udelay = 30`, `timeout = HZ`.
- Dependencies: platform/MMIO resource mapping and `i2c-algo-bit`.
- Integration role: `probe()` maps the register block, drives both lines high, copies the template bit-bang algorithm into instance storage, and registers a numbered bus using `dev->id`.
- Risks: no explicit bus recovery or electrical checks beyond reading line status; timing is fixed in code rather than firmware-configurable.
- Study notes: this is a thin hardware shim around `i2c-algo-bit`; all real protocol sequencing lives in the generic bit-bang layer.

## `sources/bpf-next/drivers/i2c/busses/i2c-via.c`
- Purpose: VIA 82C586B southbridge GPIO-based I2C driver using port I/O and `i2c-algo-bit`.
- Important symbols/config: PM config offsets (`PM_CFG_*`), GPIO-derived line registers (`I2C_DIR/OUT/IN`), and the open-drain emulation trick of toggling direction rather than data.
- Dependencies: PCI config-space access, legacy I/O port region management, and `i2c-algo-bit`.
- Integration role: `probe()` picks PM base register by silicon revision, reserves the GPIO I/O window, initializes SCL/SDA low in output/data registers, and registers a single global `vt586b_adapter`.
- Risks: singleton global state (`pm_io_base`, static adapter) means only one controller is supported; correctness depends on undocumented GPIO electrical behavior noted in comments.
- Study notes: “high” is implemented by setting the pin to input and relying on pull-ups, which is the key hardware-specific detail for understanding the bit-bang callbacks.

## `sources/bpf-next/drivers/i2c/busses/i2c-viai2c-common.c`
- Purpose: Shared transfer core for VIA/Wondermedia/Zhaoxin platform I2C controllers, providing wait, init, byte-mode transfer, and IRQ-side progression helpers.
- Important symbols/config: `viai2c_wait_bus_not_busy()`, `viai2c_xfer()`, `viai2c_irq_xfer()`, and shared state fields in `struct viai2c` such as `msg`, `xfered_len`, `ret`, `last`, and `platform`.
- Dependencies: the companion header’s register definitions, platform-specific interrupt handlers in per-platform drivers, and Linux completion-based waits.
- Integration role: platform drivers call `viai2c_init()` for common allocation/mapping, use `viai2c_xfer()` as their adapter algorithm in byte mode, and delegate IRQ progress to `viai2c_irq_xfer()`.
- Risks: platform-specific conditionals are pervasive, especially around `I2C_M_NOSTART` and when `CPU_RDY` must be asserted; a mismatch between ISR behavior and these helpers would break transfers.
- Study notes: write/read helpers program `CR`/`TCR`, arm a completion, and then sleep until the ISR advances `xfered_len` through `viai2c_irq_xfer()`.

## `sources/bpf-next/drivers/i2c/busses/i2c-viai2c-common.h`
- Purpose: Shared ABI/header for VIAI2C-family drivers, defining register offsets, bit fields, platform/mode enums, `struct viai2c`, and common helper prototypes.
- Important symbols/config: `VIAI2C_REG_*`, `VIAI2C_CR_*`, `VIAI2C_TCR_*`, `VIAI2C_ISR_*`, `VIAI2C_TIMEOUT`, platform IDs (`VIAI2C_PLAT_WMT`, `VIAI2C_PLAT_ZHAOXIN`), and mode IDs (`BYTE_MODE`, `FIFO_MODE`).
- Dependencies: standard kernel headers for MMIO, I2C, IRQ, platform devices, and delay helpers.
- Integration role: centralizes the hardware contract shared between `i2c-viai2c-common.c`, Wondermedia, and Zhaoxin frontends.
- Risks: `struct viai2c` exposes many mutable fields used directly by platform code; state coupling is tight and not strongly encapsulated.
- Study notes: this file is the quickest way to understand shared register semantics and what common state the platform-specific drivers are expected to maintain.

## `sources/bpf-next/drivers/i2c/busses/i2c-viai2c-wmt.c`
- Purpose: Wondermedia-specific frontend built on the VIAI2C common core.
- Important symbols/config: Wondermedia timing registers/values (`REG_TR`, `TR_STD`, `TR_HS`, `MCR_APB_166M`), `wmt_i2c_reset_hardware()`, and `wmt_i2c_algo` exposing `I2C_FUNC_NOSTART`.
- Dependencies: OF clock lookup and `clock-frequency`, common VIAI2C helpers, and a platform IRQ handler that interprets `VIAI2C_ISR_*`.
- Integration role: `probe()` creates common state, requests IRQ, gets/sets clock, chooses fast-mode based on DT, initializes adapter metadata, resets hardware, and registers the adapter.
- Risks: `wmt_i2c_reset_hardware()` enables the clock and leaves it enabled until remove/error cleanup; transfer semantics depend on Wondermedia-specific `CPU_RDY` handling in the common core.
- Study notes: the ISR is thin: clear status, translate NACK/timeout into errno, otherwise delegate byte progression to `viai2c_irq_xfer()`.

## `sources/bpf-next/drivers/i2c/busses/i2c-viai2c-zhaoxin.c`
- Purpose: Zhaoxin-specific VIAI2C frontend adding FIFO-mode transfers, ACPI speed selection, and resume handling.
- Important symbols/config: Zhaoxin register set (`ZXI2C_*`), FIFO size 32, `struct viai2c_zhaoxin`, speed parameter table `zxi2c_speed_params_table`, and `zxi2c_quirks` with `I2C_AQ_NO_ZERO_LEN | I2C_AQ_COMB_WRITE_THEN_READ`.
- Dependencies: ACPI, common VIAI2C byte-mode helpers, IRQ sharing, and `i2c_acpi_find_bus_speed()`.
- Integration role: `zxi2c_xfer()` selects FIFO mode only for single-message transfers of length >=2 when HW supports it, otherwise falls back to common byte mode; `probe()` initializes common state, IRQ, platform-private speed settings, adapter, and ACPI linkage.
- Risks: FIFO vs byte mode switching has nuanced conditions; revision-dependent behavior (`priv->hrv`) affects when TX/RX end bits are set, so studying hardware revision semantics matters.
- Study notes: `zxi2c_get_bus_speed()` validates firmware-programmed timing against “golden” values and may override suspicious BIOS settings while logging a warning.

## `sources/bpf-next/drivers/i2c/busses/i2c-viapro.c`
- Purpose: VIA SMBus host controller driver for multiple southbridge generations, exposing SMBus operations rather than generic raw I2C master transfers.
- Important symbols/config: SMBus register window (`SMBHST*`, `SMBBLKDAT`), transaction type constants (`VT596_*`), module params `force` and `force_addr`, and feature flag `FEATURE_I2CBLOCK`.
- Dependencies: PCI config space, ACPI region conflict checks, legacy I/O port access, and `i2c_algorithm.smbus_xfer`.
- Integration role: `probe()` discovers/forces SMBus base, optionally enables the controller in PCI config, determines block-transaction capability by device/revision, registers the adapter, then deliberately returns `-ENODEV` so other PCI drivers can still bind the device.
- Risks: force-enabling and force-address programming are explicitly dangerous; global singleton state (`vt596_smba`, `vt596_pdev`, `vt596_adapter`) assumes one controller only.
- Study notes: `vt596_transaction()` is the critical polling engine; all higher-level SMBus op variants in `vt596_access()` reduce to programming registers then invoking that helper.

## `sources/bpf-next/drivers/i2c/busses/i2c-viperboard.c`
- Purpose: USB-backed I2C controller driver for the Nano River Technologies Viperboard, layered on the board’s MFD parent.
- Important symbols/config: module param `i2c_bus_freq`, Viperboard-specific message structs from `linux/mfd/viperboard.h`, `vprbrd_algorithm`, and adapter quirks capping read/write length at 2048 bytes.
- Dependencies: parent `struct vprbrd` state from platform data/driver data, USB bulk/control messaging, mutex serialization via parent `vb->lock`, and I2C core.
- Integration role: `probe()` translates the frequency parameter to a device-specific constant, sends a control message to configure bus speed, fills adapter metadata, and registers the adapter as a child platform device.
- Risks: read/write message framing is highly protocol-specific and manually chunked; `probe()` checks the frequency enum with a condition that looks inverted (`<= ...10KHZ && >= ...6MHZ`), worth reviewing against enum ordering.
- Study notes: reads are two-step: address/length announcement then bulk receive(s); writes push payload first, then send address metadata, then poll status.

## `sources/bpf-next/drivers/i2c/busses/i2c-virtio.c`
- Purpose: Virtio I2C adapter driver implementing Linux I2C transfers over a virtqueue according to the Virtio I2C spec.
- Important symbols/config: `struct virtio_i2c_req`, mandatory feature `VIRTIO_I2C_F_ZERO_LENGTH_REQUEST`, `virtio_i2c_prepare_reqs()`, and `VIRTIO_I2C_FLAGS_FAIL_NEXT` for multi-message failure semantics.
- Dependencies: virtio core/virtqueues, `linux/virtio_i2c.h`, I2C DMA-safe message buffer helpers, and ACPI companion propagation.
- Integration role: `probe()` validates the required feature, allocates driver state, sets up a single virtqueue, publishes an `i2c_adapter`, and tears queues down on remove/freeze.
- Risks: `out_hdr.flags` is ORed without visible per-request zeroing beyond `kzalloc`; partial queueing is explicitly tolerated by kicking the device to drain already-submitted messages before returning a partial count.
- Study notes: each I2C message becomes one virtqueue request with OUT header, optional data buffer, and IN status header; completion counts successful messages until the first wait/status failure.

## `sources/bpf-next/drivers/i2c/busses/i2c-xgene-slimpro.c`
- Purpose: SMBus/I2C-over-mailbox driver for X-Gene SLIMpro firmware, supporting both OF mailbox channels and ACPI PCC mailbox transport.
- Important symbols/config: mailbox message encoding macros (`SLIMPRO_IIC_ENCODE_MSG`, buffer-address flags), DMA buffer use for block transfers, `MAILBOX_OP_TIMEOUT`, and protocol selectors (`SLIMPRO_IIC_SMB_PROTOCOL`, `SLIMPRO_IIC_I2C_PROTOCOL`).
- Dependencies: mailbox framework, PCC/ACPI shared memory, DMA mapping API, platform device/OF/ACPI discovery, and `i2c_algorithm.smbus_xfer`.
- Integration role: `probe()` acquires either a normal mailbox or PCC mailbox, sets DMA mask, initializes a SMBus-only adapter, and registers it; callbacks complete blocked or PCC-driven transactions.
- Risks: functionality is limited to SMBus-style operations and block I2C/SMBus transfers; correctness depends on firmware response format and mailbox completion behavior.
- Study notes: simple byte/word operations pack data directly into 3 dwords; block ops instead DMA-map `ctx->dma_buffer` and encode the buffer address into mailbox payload words.

## `sources/bpf-next/drivers/i2c/busses/i2c-xiic.c`
- Purpose: Full-featured Xilinx IIC/AXI IIC master driver with interrupt-driven normal mode, atomic transfer mode, dynamic vs standard transaction paths, runtime PM, and timing register programming.
- Important symbols/config: large XIIC register/interrupt map, `struct xiic_i2c`, dynamic-mode constraints (`MAX_READ_LENGTH_DYNAMIC`, quirk `DYNAMIC_MODE_READ_BROKEN_BIT`), runtime PM timeouts, and timing tables for 100k/400k/1M.
- Dependencies: platform/MMIO/IRQ/clock/runtime PM/device properties, optional platform data for predeclared clients, and extensive I2C core support including `xfer_atomic`.
- Integration role: `probe()` maps resources, detects endianness, enables runtime PM, optionally configures clock-frequency-derived timing, requests threaded IRQ, initializes the core, and registers a numbered adapter.
- Risks: state machine is intricate: dynamic vs standard mode, TX/RX FIFO thresholds, SMBus block read special casing, and separate atomic/non-atomic paths. Transfer failure handling relies heavily on reinit/reset and correct interrupt sequencing.
- Study notes: key entry points are `xiic_start_xfer()`, `__xiic_start_xfer()`, `xiic_start_send()`, `xiic_start_recv()`, and `xiic_process()`; reading those together gives the real transaction model.

## `sources/bpf-next/drivers/i2c/busses/i2c-xlp9xx.c`
- Purpose: Broadcom XLP9xx/5xx I2C bus controller driver with FIFO-based master transfers and SMBus block-read length handling.
- Important symbols/config: controller register map (`XLP9XX_I2C_*`), FIFO size 128, timeout constants, interrupt mask bits, and SMBus alert support via `i2c_new_smbus_alert_device()`.
- Dependencies: platform/MMIO/IRQ/optional clock/device property, ACPI companion linkage, and completion-driven interrupt handling.
- Integration role: `probe()` maps MMIO, obtains primary IRQ and optional SMBAlert IRQ, chooses bus frequency from property/default, initializes hardware, requests IRQ, registers the adapter, and optionally instantiates an ARA client.
- Risks: receive-length (`I2C_M_RECV_LEN`) logic dynamically rewrites controller receive length after seeing the first byte; bugs here could over/under-read FIFO contents. Bus-busy recovery is a full controller reinit.
- Study notes: transfer setup is centralized in `xlp9xx_i2c_xfer_msg()`, with RX/TX FIFO maintenance split into `xlp9xx_i2c_fill_tx_fifo()` and `xlp9xx_i2c_drain_rx_fifo()`.

## `sources/bpf-next/drivers/i2c/busses/scx200_acb.c`
- Purpose: ACCESS.bus/SMBus driver for NatSemi SCx200 and AMD CS5535/5536 hardware using a polled software state machine over legacy I/O ports.
- Important symbols/config: `enum scx200_acb_state`, register bits (`ACBST_*`, `ACBCTL*`), module param array `base[]`, and per-interface state in `struct scx200_acb_iface`.
- Dependencies: I/O port region reservation, optional platform device for PCI-based exposure, ISA scanning via `pci_dev_present()`, and SMBus-only `i2c_algorithm.smbus_xfer`.
- Integration role: creates adapters either from configured ISA bases or from a platform device resource; transactions run synchronously by issuing START and repeatedly polling `ACBST`.
- Risks: polling/state-machine approach is timing-sensitive and fully synchronous; errors set `needs_reset`, causing controller reinitialization before future transfers.
- Study notes: `scx200_acb_machine()` is the protocol engine; each polled status byte advances address, command, repeated-start, read, or write phases until `state_idle`.

## `sources/bpf-next/drivers/i2c/i2c-atr.c`
- Purpose: Core library for I2C Address Translators, creating child adapters that rewrite client addresses to alias addresses on a parent bus.
- Important symbols/config: `struct i2c_atr`, `struct i2c_atr_chan`, alias-pool machinery, flags such as `I2C_ATR_F_STATIC` and `I2C_ATR_F_PASSTHROUGH`, and notifier-driven attach/detach of remote clients.
- Dependencies: I2C core, firmware-node properties (`i2c-alias-pool`, child `i2c-atr` nodes), bus notifier API, lockdep key registration, and caller-provided `i2c_atr_ops` implementing `attach_addr`/`detach_addr`.
- Integration role: `i2c_atr_new()` builds an ATR instance over a parent adapter, `i2c_atr_add_adapter()` publishes translated child buses, and transfer hooks rewrite addresses before calling `i2c_transfer()`/`i2c_smbus_xfer()` on the parent.
- Risks: alias replacement under pressure is LRU-like and can evict non-fixed mappings; correctness for multi-target transactions depends on the temporary `fixed` marking done in `i2c_atr_map_msgs()`.
- Study notes: understand three layers: alias pool allocation, per-channel address-to-alias list management, and transfer-time map/unmap of `struct i2c_msg.addr`.

## `sources/bpf-next/drivers/i2c/i2c-boardinfo.c`
- Purpose: I2C core helper for registering statically declared board devices before adapters appear.
- Important symbols/config: exported globals `__i2c_board_lock`, `__i2c_board_list`, and `__i2c_first_dynamic_bus_num`; main API `i2c_register_board_info()`.
- Dependencies: I2C core internal type `struct i2c_devinfo` from `i2c-core.h`, list/rwsem allocation helpers, and optional resource array duplication.
- Integration role: board/arch code calls `i2c_register_board_info()` early; the core later matches these declarations when adapters with the target bus number register.
- Risks: only shallow-copies `i2c_board_info` except for `resources`; embedded pointers in board info must remain valid, as noted in the function comment.
- Study notes: the function also reserves static bus numbers by advancing `__i2c_first_dynamic_bus_num`, even if `len == 0`.

## `sources/bpf-next/drivers/i2c/i2c-core-acpi.c`
- Purpose: ACPI support layer for I2C core: enumerate ACPI-described clients, derive bus speed, resolve IRQs, create clients from `I2cSerialBus` resources, and optionally provide an ACPI GSBUS OpRegion handler.
- Important symbols/config: `i2c_acpi_get_i2c_resource()`, `i2c_acpi_find_bus_speed()`, `i2c_acpi_get_irq()`, ACPI notifier `i2c_acpi_notifier`, force-speed ID tables for specific touch devices, and `CONFIG_ACPI_I2C_OPREGION` handler code.
- Dependencies: ACPI device/resource walking APIs, I2C core client/adapter lookup helpers, firmware-node integration, and SMBus/I2C transfer primitives.
- Integration role: adapter drivers call helpers to enumerate children and derive clock speed; hotplug/reconfiguration is handled by the ACPI notifier; OpRegion support routes AML GSBUS accesses through temporary `i2c_client` objects.
- Risks: speed selection is policy-heavy and includes hardcoded device-ID overrides to force 100kHz or 400kHz; OpRegion multibyte access allocates temporary buffers/clients and depends on AML-provided protocol correctness.
- Study notes: the core lookup object `struct i2c_acpi_lookup` threads through enumeration, speed discovery, and indexed-resource client creation, so it is the central data structure to follow.
