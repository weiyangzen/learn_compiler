## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-core.c`
- Purpose: main probe/open/stop/IRQ/runtime-PM logic for Microchip MCP2517FD/MCP2518FD/MCP251863 SPI CAN-FD controllers; wires Linux CAN netdev lifecycle to chip mode, clock, ECC, GPIO, timestamp, FIFO, and interrupt handling.
- Important symbols/config: per-model `mcp251xfd_devtype_data_*` quirk tables; CAN timing constants `mcp251xfd_bittiming_const`, `mcp251xfd_data_bittiming_const`, `mcp251xfd_tdc_const`; chip mode helpers `mcp251xfd_chip_*`; IRQ dispatch in `mcp251xfd_irq`; probe/autodetect in `mcp251xfd_probe()` and `mcp251xfd_register_chip_detect()`.
- Dependencies/integration: uses regmap accessors from `mcp251xfd-regmap.c`, ring/FIFO/timestamp helpers from sibling files, Linux CAN core (`open_candev`, `can_bus_off`, `can_rx_offload_*`), SPI/clk/regulator/runtime PM/GPIO subsystems, and OF/SPI device tables for binding.
- Risks/study notes: this file encodes many silicon errata workarounds and mode-transition retries; error paths aggressively dump state and disable interrupts; RX_INT and XSTBYEN repurpose GPIO pins and can conflict with gpiochip use; runtime suspend/resume performs soft reset + clock re-init, so state reconstruction depends on higher-level start paths.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-crc16.c`
- Purpose: local CRC16 implementation for MCP251xFD SPI CRC framing because the generic kernel CRC16 does not match the controller’s bit ordering.
- Important symbols/config: lookup table `mcp251xfd_crc16_table`; byte step `mcp251xfd_crc16_byte()`; exported helpers `mcp251xfd_crc16_compute()` and `mcp251xfd_crc16_compute2()`.
- Dependencies/integration: consumed by CRC regmap paths and TX/register command builders to append or verify SPI transaction CRCs.
- Risks/study notes: algorithm choice is controller-specific; any table or byte-order change would break all CRC-protected register/RAM accesses.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-dump.c`
- Purpose: builds a devcoredump snapshot of controller register spaces plus TEF/RX/TX ring metadata for post-failure diagnostics.
- Important symbols/config: object writer state `mcp251xfd_dump_iter`; dumped ranges `mcp251xfd_dump_reg_space[]`; typed object emitters for registers and rings; public entrypoint `mcp251xfd_dump()`.
- Dependencies/integration: uses `dev_coredumpv()`, `priv->map_reg/map_rx`, and ring state from `mcp251xfd_priv`; layout is defined by `mcp251xfd-dump.h`.
- Risks/study notes: dump content is best-effort, skipping ranges whose bulk reads fail; file size is computed up front and vmalloc’d, so failures are non-fatal but lose evidence; format is little-endian object records, effectively a debugging ABI.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-dump.h`
- Purpose: shared on-wire/in-memory format definitions for MCP251xFD devcoredump objects.
- Important symbols/config: `MCP251XFD_DUMP_MAGIC`; object type enum (`REG`, `TEF`, `RX`, `TX`, `END`); ring key enum; packed header/value structs `mcp251xfd_dump_object_header` and `mcp251xfd_dump_object_reg`.
- Dependencies/integration: consumed by dump producer code; any userspace decoder must match these enums and little-endian fields.
- Risks/study notes: negative enum value for `END` becomes a 32-bit encoded type in the dump stream; changing enum ordering would break dump readers.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ethtool.c`
- Purpose: exposes ring sizing and IRQ coalescing controls through ethtool, backed by the controller RAM layout model.
- Important symbols/config: `mcp251xfd_ring_get/set_ringparam()`, `mcp251xfd_ring_get/set_coalesce()`, and `mcp251xfd_ethtool_init()`.
- Dependencies/integration: relies on `can_ram_get_layout()` and the global `mcp251xfd_ram_config`; updates `priv->rx_obj_num`, `priv->tx->obj_num`, and coalescing thresholds later consumed by ring allocation/init.
- Risks/study notes: changes are rejected with `-EBUSY` if they would alter active ring/coalescing state while the netdev is running; FD/non-FD mode affects valid RAM layouts.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ram.c`
- Purpose: computes legal RX/TX object counts and coalescing partitions within fixed controller RAM and FIFO-depth constraints.
- Important symbols/config: `can_ram_clamp()`, `can_ram_rounddown_pow_of_two()`, and exported `can_ram_get_layout()`.
- Dependencies/integration: generic helper for MCP251xFD ethtool setup and ring allocation; parameterized by `struct can_ram_config` from `mcp251xfd-ram.h`.
- Risks/study notes: the logic intentionally rounds FIFO populations to powers of two and reserves part of FIFO 0 for coalescing; invalid user requests silently degrade to legal layouts rather than failing.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ram.h`
- Purpose: declares the generic RAM-layout model used to size CAN controller RX/TX FIFOs and coalescing regions.
- Important symbols/config: `enum can_ram_mode`, `struct can_ram_obj_config`, `struct can_ram_config`, `struct can_ram_layout`, and `can_ram_get_layout()`.
- Dependencies/integration: shared between MCP251xFD ring code and ethtool code; depends only on ethtool request structs and simple scalar constraints.
- Risks/study notes: this header defines an internal sizing contract rather than hardware register layout, but its fields directly shape ring sizes and therefore memory map calculations.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-regmap.c`
- Purpose: custom regmap bus backend for MCP251xFD SPI accesses, supporting both plain and CRC-protected protocols plus partial-register update logic.
- Important symbols/config: nocrc/crc gather write/read/update functions; `mcp251xfd_update_bits_read_reg()` status table; register access table `mcp251xfd_reg_table`; bus/config pairs `mcp251xfd_bus_nocrc` and `mcp251xfd_bus_crc`; public `mcp251xfd_regmap_init()`.
- Dependencies/integration: uses CRC helpers, SPI command builders from `mcp251xfd.h`, per-device quirk flags, and shared DMA-safe transfer buffers stored in `mcp251xfd_priv`.
- Risks/study notes: contains silicon errata workaround that splits IOCON writes to avoid clearing `LAT0/LAT1`; CRC read path has special-case recovery for `TBC` and first `OSC` reads; `map_reg` and `map_rx` can point to different regmaps depending on quirks, so caller assumptions about access mode matter.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ring.c`
- Purpose: allocates logical RX/TEF/TX rings, maps them into controller RAM/FIFOs, and prebuilds SPI messages for common FIFO register operations.
- Important symbols/config: `mcp251xfd_cmd_prepare_write_reg()` builds register-write frames with optional CRC; `mcp251xfd_ring_init_tef/rx/tx()` populate ring metadata and precomputed transfers; `mcp251xfd_ring_alloc()` chooses object sizes/counts per CAN/CAN-FD mode; exported `mcp251xfd_ram_config`.
- Dependencies/integration: driven by ethtool/RAM layout settings, used during device open/start; timers `rx_irq_timer`/`tx_irq_timer` re-enable interrupts when coalescing is active.
- Risks/study notes: correctness depends on ring object counts being powers of two; code assumes TEF size matches TX object count; several SPI transfer arrays rely on the last transfer having `cs_change=0` to avoid leaving chip-select asserted.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-rx.c`
- Purpose: receives frames from controller RX FIFOs, converts hardware objects into Linux CAN/CAN-FD skbs, timestamps them, and advances FIFO tail pointers.
- Important symbols/config: FIFO state helpers, `mcp251xfd_get_rx_len()`, `mcp251xfd_hw_rx_obj_to_skb()`, `mcp251xfd_handle_rxif_ring()`, and public `mcp251xfd_handle_rxif()`.
- Dependencies/integration: uses `priv->map_rx` bulk reads, ring metadata from `mcp251xfd-ring.c`, timecounter-based timestamp conversion, and CAN RX offload queueing.
- Risks/study notes: includes erratum workaround using monotonically increasing timestamps to detect stale RX objects when FIFO head bits are corrupted; on `-EBADMSG` it only advances over known-good frames; RX IRQ coalescing forces ring 0 handling even without explicit RXIF bits.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-tef.c`
- Purpose: handles the Transmit Event FIFO, completing echo skbs, publishing TX timestamps, freeing queue space, and detecting stale TEF entries.
- Important symbols/config: `mcp251xfd_get_tef_len()`, `mcp251xfd_tef_obj_read()`, `mcp251xfd_handle_tefif_one()`, and public `mcp251xfd_handle_tefif()`.
- Dependencies/integration: tied to TX ring bookkeeping in `mcp251xfd-tx.c` and shared `can_rx_offload_get_echo_skb_queue_timestamp()` completion path; uses TEF `uinc_xfer` prepared by ring init.
- Risks/study notes: erratum workaround validates TEF sequence numbers against expected tail; TEF completion also clears remembered ECC state, so TX/ECC recovery behavior depends on successful TEF progress.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-timestamp.c`
- Purpose: maintains hardware timestamp continuity by wrapping the controller’s 32-bit time base counter with Linux `cyclecounter`/`timecounter`.
- Important symbols/config: `mcp251xfd_timestamp_raw_read()`, delayed work `mcp251xfd_timestamp_work()`, and lifecycle helpers `mcp251xfd_timestamp_init/start/stop()`.
- Dependencies/integration: invoked from core start/stop and RX/TX timestamp helpers in `mcp251xfd.h`.
- Risks/study notes: delayed work periodically reads the counter to prevent wrap ambiguity; if raw reads fail, timestamps may become inaccurate but the driver does not hard-fail traffic.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-tx.c`
- Purpose: converts outgoing skbs into controller TX objects, schedules SPI transfer + request-to-send, and handles async fallback when immediate SPI submission is busy.
- Important symbols/config: `mcp251xfd_tx_obj_from_skb()` encodes CAN/CAN-FD ID/flags/DLC/data and optional CRC; `mcp251xfd_start_xmit()` manages queue flow and echo skb ownership; `mcp251xfd_tx_obj_write_sync()` is the workqueue retry path.
- Dependencies/integration: uses TX ring data from `mcp251xfd-ring.c`, CRC helpers, CAN echo APIs, and the TEF path for completion/timestamps.
- Risks/study notes: queue stop/wake is driven by ring fullness and workqueue busy state; error recovery drops the skb and rewinds `tx_ring->head`; payload sanitization pads unused bytes, which is important for deterministic CRC and controller RAM contents.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd.h`
- Purpose: central private header defining controller registers, SPI command formats, quirks, ring/transfer structs, helper macros, and cross-file prototypes.
- Important symbols/config: full register map and bit definitions; quirk flags (`CRC_*`, `ECC`, `HALF_DUPLEX`, `MAB_NO_WARN`); packed wire structs (`mcp251xfd_buf_cmd*`, `mcp251xfd_map_buf_*`, TX/RX/TEF objects); `struct mcp251xfd_priv`; address/ring/timestamp helper inlines.
- Dependencies/integration: shared by the whole MCP251xFD driver family; many helpers encode ABI-like SPI frame layout and RAM object placement used directly on the wire.
- Risks/study notes: structure packing/endian annotations are critical for SPI correctness; ring helper math assumes power-of-two object counts; register and RAM address helpers form the basis for every transfer builder.

## `sources/bpf-next/drivers/net/can/sun4i_can.c`
- Purpose: platform CAN driver for Allwinner SUN4I/SUN7I/R40/D1 controllers using MMIO registers and a simple single-buffer TX/RX model.
- Important symbols/config: register/bit definitions for mode, command, status, interrupts; variant quirks via `struct sun4ican_quirks`; mode helpers `set_normal_mode()` / `set_reset_mode()`; main paths `sun4i_can_start()`, `sun4i_can_interrupt()`, `sun4ican_probe()`.
- Dependencies/integration: integrates with Linux CAN core, platform resources, optional reset control, clock management, OF match data, and basic ethtool timestamp-info exposure.
- Risks/study notes: ISR loops up to `SUN4I_CAN_MAX_IRQ`; RX uses direct register reads without rx-offload; data overrun handling resets the controller in-place; D1 differs only by acceptance-filter register offsets in the visible code.

## `sources/bpf-next/drivers/net/can/ti_hecc.c`
- Purpose: platform driver for TI HECC CAN controllers, using hardware mailboxes for TX and RX plus CAN RX offload ordered by mailbox timestamps.
- Important symbols/config: mailbox sizing macros (`HECC_MAX_TX_MBOX`, `HECC_MAX_RX_MBOX`); register helpers `hecc_*`; reset/start/stop in `ti_hecc_reset/start/stop`; TX mailbox scheduler in `ti_hecc_xmit()`; RX offload reader `ti_hecc_mailbox_read()`; IRQ handler `ti_hecc_interrupt()`.
- Dependencies/integration: uses Linux CAN core, CAN RX offload timestamp mode, platform named MMIO resources (`hecc`, `hecc-ram`, `mbx`), optional transceiver regulator, OF property `ti,use-hecc1int`, and clock control.
- Risks/study notes: TX logic depends on mailbox-count power-of-two math and priority rollover semantics; RX overflow handling relies on overwrite protection except for the last RX mailbox; suspend/resume only toggles power-down/clock and does not visibly rebuild mailbox configuration.

## `sources/bpf-next/drivers/net/can/usb/Kconfig`
- Purpose: Kconfig menu defining selectable USB CAN interface drivers under `drivers/net/can/usb`.
- Important symbols/config: per-driver tristate options such as `CAN_GS_USB`, `CAN_KVASER_USB`, `CAN_PEAK_USB`; some entries select dependencies like `CRC16`, `NET_DEVLINK`, or `CAN_RX_OFFLOAD`.
- Dependencies/integration: controls which subdrivers or subdirectories are built and exposes user-facing help text listing supported hardware families.
- Risks/study notes: this is build configuration only; the notable implementation-facing detail is which features are auto-selected for certain drivers.

## `sources/bpf-next/drivers/net/can/usb/Makefile`
- Purpose: maps Kconfig symbols to compiled USB CAN objects/subdirectories.
- Important symbols/config: `obj-$(CONFIG_...) += ...` for each driver, including nested directories `etas_es58x/`, `kvaser_usb/`, and `peak_usb/`.
- Dependencies/integration: directly reflects `usb/Kconfig`; build inclusion is entirely symbol-driven.
- Risks/study notes: no logic here beyond build composition, but it is the authoritative manifest for which USB CAN modules live under this directory.
