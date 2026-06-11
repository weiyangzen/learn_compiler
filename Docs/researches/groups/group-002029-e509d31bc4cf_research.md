## `sources/bpf-next/drivers/input/rmi4/rmi_f03.c`
- Purpose: RMI Function 03 handler for PS/2 pass-through. It exposes a `serio` port so downstream PS/2 consumers can talk to devices tunneled through an RMI sensor.
- Important symbols: `struct f03_data` stores passthrough state; `rmi_f03_initialize()` parses F03 query registers to discover `device_count` and RX queue depth; `rmi_f03_pt_{write,open,close}()` implement the serio transport; `rmi_f03_attention()` drains output buffers and forwards bytes via `serio_interrupt()`.
- Dependencies: core RMI helpers (`rmi_read*`, `rmi_write*`, IRQ mask management), serio APIs, and the transport-provided `attn_data` fast path in `struct rmi_driver_data`.
- Integration role: this is the bridge used by other RMI GPIO/button functions (`F30`, `F3A`) when they want to overwrite trackstick button state through `rmi_f03_overwrite_button()` and `rmi_f03_commit_buttons()`.
- Risks: queue length is trusted from device queries and used to size stack reads up to the fixed `RMI_F03_QUEUE_LENGTH`; error handling on RX read failure injects `SERIO_TIMEOUT`; button overwrite logic only supports `BTN_LEFT..BTN_MIDDLE`.
- Study notes: pay attention to the dual input path in `attention()` (transport-supplied bytes vs direct register reads) and to the out-of-band button reporting using `PSMOUSE_OOB_EXTRA_BTNS`.

## `sources/bpf-next/drivers/input/rmi4/rmi_f11.c`
- Purpose: RMI Function 11 2D touch sensor driver. It parses highly variable query layouts, builds a packet map, and reports absolute/relative multitouch data through shared `rmi_2d_sensor` helpers.
- Important symbols: `struct f11_2d_sensor_queries` captures capability bits across many query registers; `f11_2d_construct_data()` computes packet layout; `rmi_f11_get_query_parameters()` walks optional query blocks; `rmi_f11_finger_handler()` decodes finger states and reports MT events.
- Dependencies: Linux input/MT APIs, DT/platform sensor data (`rmi_2d_sensor_of_probe`), `rmi_2d_sensor_*` processing/reporting helpers, transport `attn_data`, and RMI control/data register access.
- Integration role: this is the older Synaptics 2D sensor path, translating firmware-described packets into the generic in-kernel 2D sensor abstraction and IRQ mask programming.
- Risks: `rmi_f11_config()` writes control registers back to `fn->fd.query_base_addr` instead of `control_base_addr`, which looks like a direct address bug in visible code; packet parsing depends on correct query interpretation and partial attention payloads intentionally truncate finger processing to “complete” objects only.
- Study notes: the file is mostly query-schema logic; the actual event path is compact once `sensor->data_pkt` pointers are constructed. The `has_acm` path also changes expected attention size.

## `sources/bpf-next/drivers/input/rmi4/rmi_f12.c`
- Purpose: RMI Function 12 driver for newer 2D touch sensors using register descriptors instead of the F11-style hardcoded query walk.
- Important symbols: `struct f12_data` tracks register descriptors and offsets for Data1/Data5/Data6/Data9/Data15; `rmi_f12_read_sensor_tuning()` extracts geometry and physical size; `rmi_f12_process_objects()` decodes 8-byte per-object touch records; `rmi_f12_write_control_regs()` toggles dribble in Control20.
- Dependencies: register-descriptor helpers (`rmi_read_register_desc`, `rmi_get_register_desc_item`, `rmi_register_desc_calc_*`), `rmi_2d_sensor` helpers, MT input APIs, platform/OF sensor data.
- Integration role: descriptor-driven successor to F11, mapping F12’s flexible data register layout into the same generic 2D input reporting path.
- Risks: object decoding only maps a subset of defined object types to specific `RMI_2D_OBJECT_*` values; relative data support is detected but not visibly reported here; attention-size logic differs depending on whether transport already supplies HID attention payloads.
- Study notes: the descriptor parsing in probe is the key part to study; it decides both what the device can report and which pieces are expected in attention data.

## `sources/bpf-next/drivers/input/rmi4/rmi_f1a.c`
- Purpose: RMI Function 1A button driver driven by firmware/device properties.
- Important symbols: `struct f1a_data` stores the shared input device plus a dynamically loaded keymap; `rmi_f1a_parse_device_properties()` reads `linux,keycodes`; `rmi_f1a_attention()` reads a one-byte button bitmask and reports keys.
- Dependencies: generic firmware property API (`device_property_*`), shared input device from `rmi_driver_data`, core RMI block reads.
- Integration role: optional button-function handler that adds capabilities to the already-created RMI input device when platform firmware supplies the mapping.
- Risks: only a single byte of button state is read, so visible code supports at most 8 buttons; no `input_sync()` is issued here, so synchronization behavior depends on surrounding input stack usage.
- Study notes: this driver is intentionally minimal; almost all behavior is platform-data driven.

## `sources/bpf-next/drivers/input/rmi4/rmi_f21.c`
- Purpose: RMI Function 21 forcepad/click reporting driver. It reports one logical button, defaulting to `BTN_LEFT`.
- Important symbols: `struct f21_data` stores offsets/sizes for attention payload vs data register reads; `rmi_f21_attention()` extracts the force-click bit; `rmi_f21_probe()` derives report layout.
- Dependencies: shared input device from `rmi_driver_data`, generic RMI IRQ/config infrastructure, `input_report_key()`.
- Integration role: adds buttonpad semantics to the RMI input device and adapts to two report formats.
- Risks: visible code appears to parse `sensor_count`, `FINGER_COUNT_PRESENT`, and `NEW_REPORT_FORMAT` from `fn->fd.query_base_addr` bits instead of reading a query register, which is likely incorrect and would corrupt layout calculations; only one button is exposed.
- Study notes: the layout math is simple once the query source is trusted; verify whether `query_base_addr` use is intentional or a regression.

## `sources/bpf-next/drivers/input/rmi4/rmi_f30.c`
- Purpose: RMI Function 30 GPIO/LED/haptic/mechanical-button handler, mainly used here for GPIO-backed button reporting.
- Important symbols: `struct f30_data` keeps feature bits, control-block metadata, GPIO-to-key map, and optional link to F03; `rmi_f30_initialize()` parses queries and builds a control-register layout; `rmi_f30_map_gpios()` chooses input buttons; `rmi_f30_attention()` reports button state from GPIO data.
- Dependencies: RMI query/control/data access, shared input device, platform `gpio_data` policy, optional F03 linkage for trackstick button overrides.
- Integration role: maps GPIO-backed buttons on Synaptics devices into Linux key events or into PS/2 pass-through extra buttons when trackstick mode is enabled.
- Risks: `ctrl_regs_size` uses GNU `?:` shorthand (`a ?: b`), meaning zero-sized layouts fall back to the maximum buffer size; only buttons up to `TRACKSTICK_RANGE_END` are considered for mapping; behavior depends heavily on control register semantics established elsewhere.
- Study notes: the file is effectively a register-layout constructor plus button mapper. Trackstick integration mirrors the same pattern as F3A.

## `sources/bpf-next/drivers/input/rmi4/rmi_f34.c`
- Purpose: RMI Function 34 firmware update core, covering legacy v5 flow directly and delegating v7+ specifics to `rmi_f34v7.c`.
- Important symbols: `rmi_f34_command()` issues bootloader commands and waits for completion; `rmi_f34_write_blocks()` programs firmware/config block-by-block; `rmi_firmware_update()` orchestrates entering flash mode, reprobe, flashing, and reprobe back to runtime; sysfs attrs `bootloader_id`, `configuration_id`, `update_fw`, `update_fw_status`.
- Dependencies: firmware loader, RMI function/IRQ reprobe infrastructure, completion/mutex primitives, F34 metadata in `rmi_f34.h`.
- Integration role: user-facing firmware flashing entry point for the whole RMI device via sysfs on the parent `rmi_device`.
- Risks: firmware flashing tears down and rebuilds function lists mid-update, so failures can strand the device in bootloader mode; v5 image validation is strict but only covers sizes/mandatory config presence; sysfs flashing is privileged and destructive by nature.
- Study notes: separate the concerns into three layers: command transport, sysfs control plane, and update orchestration across RMI reprobe cycles.

## `sources/bpf-next/drivers/input/rmi4/rmi_f34.h`
- Purpose: shared ABI/config header for F34 flashing logic, especially the v7 image/container format.
- Important symbols: command/status constants for v5 and v7, on-flash structure layouts (`struct partition_table`, `struct container_descriptor`, `struct image_header_10`, `struct rmi_f34_firmware`), runtime state carriers `struct f34v5_data`, `struct f34v7_data`, `struct f34_data`.
- Dependencies: endian-aware kernel integer types and `BIT()`.
- Integration role: contract between `rmi_f34.c` and `rmi_f34v7.c`, and documentation-by-structure for Synaptics firmware image parsing.
- Risks: this file encodes binary layout assumptions; any mismatch in packed structure interpretation directly affects firmware parsing/programming.
- Study notes: the container and partition enums are the key vocabulary for understanding v7 flashing flow.

## `sources/bpf-next/drivers/input/rmi4/rmi_f34v7.c`
- Purpose: bootloader v7/v8 flashing backend for F34, including partition table reads, image container parsing, erase/program sequences, and bootloader entry.
- Important symbols: `rmi_f34v7_read_flash_status()`, `rmi_f34v7_write_command()`, `rmi_f34v7_read_partition_table()`, `rmi_f34v7_parse_partition_table()`, `rmi_f34v7_parse_image_info()`, `rmi_f34v7_do_reflash()`, `rmi_f34v7_start_reflash()`.
- Dependencies: F34 header layouts/constants, core RMI I/O, completions, jiffies timeouts, firmware blob contents.
- Integration role: implements the modern flashing path used by `rmi_f34.c` once the device reports bootloader version >= 7.
- Risks: image parsing trusts container offsets inside the firmware blob; update progress is counted in transferred blocks, not bytes, in some paths; partition/config size mismatches are guarded, but the workflow still performs destructive erase before all writes complete.
- Study notes: the flow is “parse device partitions, parse image containers, erase, write partition table/flash config, reset, write firmware, write configs/guest code”. That sequence is the core of the implementation.

## `sources/bpf-next/drivers/input/rmi4/rmi_f3a.c`
- Purpose: RMI Function 3A GPIO button driver, similar in role to F30 but simpler.
- Important symbols: `struct f3a_data` stores GPIO count, state buffer, mapping, and optional F03 link; `rmi_f3a_initialize()` reads Query0/Query1 and Ctrl1 to identify input GPIOs; `rmi_f3a_map_gpios()` assigns Linux button codes; `rmi_f3a_attention()` reports button changes.
- Dependencies: core RMI reads, shared input device, platform `gpio_data`, optional F03 passthrough button overwrite hooks.
- Integration role: maps another Synaptics GPIO/button function into key events or trackstick passthrough button overrides.
- Risks: `rmi_f3a_report_button()` only checks `data_regs[0] & BIT(button)`, so visible code only decodes the first 8 GPIOs even though `gpio_count` can be much larger; mapping logic again caps at `TRACKSTICK_RANGE_END`.
- Study notes: compare with F30 to see the same trackstick-button pattern without the more complex control-block layout code.

## `sources/bpf-next/drivers/input/rmi4/rmi_f54.c`
- Purpose: RMI Function 54 diagnostic imaging driver exposing touch sensor matrix reports as a V4L2 capture device.
- Important symbols: report type enum and names, `struct f54_data`, `rmi_f54_request_report()`, `rmi_f54_get_report_size()`, `rmi_f54_work()` for asynchronous polling, and the V4L2/vb2 ops tables.
- Dependencies: RMI read/write APIs, delayed work/completions, V4L2 core, videobuf2, optional F55-provided electrode overrides via `rmi_driver_data`.
- Integration role: non-input diagnostic path for raw/baseline/delta sensor imaging; it deliberately disables its IRQ bit in `config()` and polls command completion instead.
- Risks: `rmi_f54_set_input()` always programs `bytesperline/sizeimage` as 16-bit wide even for 8-bit reports; the workqueue loop relies on firmware clearing `F54_GET_REPORT`; report acquisition serializes on internal mutexes and may block user reads for up to timeout.
- Study notes: this is effectively a mini camera driver over RMI. Focus on the request/poll/read-fifo sequence and on how report types map to V4L2 formats.

## `sources/bpf-next/drivers/input/rmi4/rmi_f55.c`
- Purpose: RMI Function 55 sensor-assignment helper used to refine the active RX/TX electrode counts for consumers like F54.
- Important symbols: `struct f55_data`; `rmi_f55_detect()` reads the short query block and optionally counts enabled receiver/transmitter assignments from Control1/2.
- Dependencies: core RMI block reads and shared `rmi_driver_data` fields `num_rx_electrodes` / `num_tx_electrodes`.
- Integration role: publishes corrected matrix dimensions to the rest of the RMI stack when physical sensor assignment masks disable channels.
- Risks: visible code initializes `cfg_num_tx_electrodes` from `num_rx_electrodes` and also stores `drv_data->num_tx_electrodes = cfg_num_rx_electrodes`, which looks like a copy/paste bug; downstream diagnostics may therefore see wrong TX dimensions until assignment parsing fixes them.
- Study notes: small file, but its shared-state updates matter because F54 consults these driver-global counts.

## `sources/bpf-next/drivers/input/rmi4/rmi_i2c.c`
- Purpose: I2C transport driver for RMI devices with 16-bit register space paged through register `0xff`.
- Important symbols: `struct rmi_i2c_xport`, `rmi_set_page()`, `rmi_i2c_{read,write}_block()`, regulator setup in probe, and PM callbacks that pair regulator power sequencing with `rmi_driver_suspend/resume`.
- Dependencies: I2C core, regulator bulk API, device tree property `syna,startup-delay-ms`, transport registration APIs from `rmi_driver.h`.
- Integration role: lowest transport layer translating generic RMI block operations into paged I2C transactions and handling power rails.
- Risks: write path reallocates the TX buffer on demand under lock; page tracking is mutable shared state; suspend/resume error messages say “resume” in suspend paths, which is harmless but misleading for debugging.
- Study notes: the page-select abstraction is the key mechanism. The transport exposes only `read_block` and `write_block`; everything higher-level is transport-agnostic.

## `sources/bpf-next/drivers/input/rmi4/rmi_smbus.c`
- Purpose: SMBus transport driver for RMI devices using the Synaptics SMBus mapping-table protocol.
- Important symbols: `struct mapping_table_entry`, `struct rmi_smb_xport`, `rmi_smb_get_command_code()` for mapping RMI addresses to SMBus command codes, `rmi_smb_{read,write}_block()`, `rmi_smb_reset()`.
- Dependencies: SMBus block read/write support, host notify capability, platform data, core transport registration, RMI suspend/resume hooks.
- Integration role: alternate low-bandwidth transport where direct 16-bit register addressing is unavailable; it programs and caches an 8-entry device-side mapping table.
- Risks: `rmi_smb_write_block()` computes `block_len = min_t(int, len, SMB_MAX_COUNT)` inside the loop, so multi-block writes use the original `len` instead of remaining `cur_len`; pointer/index decrementing also advances by `SMB_MAX_COUNT` unconditionally. That visible logic is unsafe for non-32-byte multiples. Resume also force-resets SMBus state because PS/2 may have interfered.
- Study notes: understanding the mapping-table cache is essential; reads/writes first acquire a temporary command code, then use ordinary SMBus block transactions.

## `sources/bpf-next/drivers/input/rmi4/rmi_spi.c`
- Purpose: SPI transport driver for RMI devices, with support for optional per-byte read/write delays from platform data/DT.
- Important symbols: `struct rmi_spi_xport`, transfer pool manager `rmi_spi_manage_pools()`, generic `rmi_spi_xfer()`, page select via `rmi_set_page()`, and DT parsing for `spi-rx-delay-us` / `spi-tx-delay-us`.
- Dependencies: SPI core, `rmi_driver.h` transport registration, OF property helpers, optional platform SPI configuration (`bits_per_word`, `mode`, delays).
- Integration role: transport backend converting generic RMI block I/O into SPI messages, including buffer pooling for DMA-safe and delayed transfers.
- Risks: `rmi_set_page()` updates `rmi_spi->page` when `ret` is nonzero rather than on success, which appears inverted and can corrupt page tracking after failures; `RMI_SPI_V2_*` op cases are declared but not implemented in command packing here.
- Study notes: the transport is mostly buffer/message construction. The per-byte delay mode explains why it maintains arrays of `spi_transfer` objects.

## `sources/bpf-next/drivers/input/serio/Kconfig`
- Purpose: configuration menu for the serio subsystem and concrete PS/2/serial input host drivers.
- Important symbols/configuration: top-level `CONFIG_SERIO`, library/helper options like `SERIO_LIBPS2`, raw/user-space access options (`SERIO_RAW`, `USERIO`), and platform/controller-specific drivers (`SERIO_I8042`, `SERIO_GPIO_PS2`, `SERIO_APBPS2`, etc.).
- Dependencies: many entries depend on architecture or bus symbols (`TTY`, `PCI`, `OF`, `HAS_IOMEM`, `ARCH_MIGHT_HAVE_PC_SERIO`, `HYPERV_VMBUS`).
- Integration role: this controls whether the serio core and the individual host drivers in `drivers/input/serio/` are built, which matters for F03’s pass-through serio port consumers.
- Risks: none in code flow, but build-time feature combinations determine whether PS/2 passthrough devices can actually bind to consumers.
- Study notes: for this subset, `SERIO` is the main bridge between RMI F03 passthrough and traditional PS/2 stack drivers like `psmouse`/`atkbd`.

## `sources/bpf-next/drivers/input/serio/Makefile`
- Purpose: build manifest wiring each `CONFIG_SERIO_*` symbol to its object files.
- Important symbols/configuration: `obj-$(CONFIG_SERIO)` builds `serio.o`; remaining lines map individual host drivers such as `altera_ps2.o`, `ambakmi.o`, `apbps2.o`, `arc_ps2.o`, `gscps2.o`.
- Dependencies: Kconfig symbol values.
- Integration role: ties the Kconfig menu to actual compilation units; useful for understanding which low-level serio hosts exist in this repo subset.
- Risks: none visible; purely declarative.
- Study notes: this file is the quickest inventory of serio backends available to consume PS/2 traffic.

## `sources/bpf-next/drivers/input/serio/altera_ps2.c`
- Purpose: host driver for the Altera University Program PS/2 controller, exposing one `serio` port.
- Important symbols: `struct ps2if`, IRQ handler `altera_ps2_rxint()`, simple MMIO write path `altera_ps2_write()`, and open/close functions that toggle RX IRQs.
- Dependencies: platform resources, IRQs, MMIO helpers, serio core, OF compatibles `ALTR,ps2-1.0` / `altr,ps2-1.0`.
- Integration role: classic serio host adapter for Altera FPGA-based PS/2 hardware.
- Risks: RX loop trusts status word layout and reports no parity/frame flags; transmit path is fire-and-forget with no timeout/ready check.
- Study notes: straightforward minimal serio host; good reference for the basic serio registration pattern.

## `sources/bpf-next/drivers/input/serio/ambakmi.c`
- Purpose: serio driver for ARM AMBA PL050 KMI keyboard/mouse controllers.
- Important symbols: `struct amba_kmi_port`, interrupt handler `amba_kmi_int()`, polled write path `amba_kmi_write()`, clock/IRQ setup in `amba_kmi_open()`.
- Dependencies: AMBA bus, PL050 register definitions from `<linux/amba/kmi.h>`, clock framework, serio core.
- Integration role: platform serio host for ARM systems using PL050-compatible KMI blocks.
- Risks: manual resource management uses plain `kzalloc`/`kfree` and explicit `ioremap`/`iounmap`; probe error paths are easy to get wrong, though the visible ones are mostly handled. Writes return `SERIO_TIMEOUT` directly on TX busy exhaustion.
- Study notes: unlike many newer drivers here, it predates heavy `devm_*` use and is useful for understanding older serio host patterns.

## `sources/bpf-next/drivers/input/serio/ams_delta_serio.c`
- Purpose: serio adapter for the Amstrad Delta/E3 mailboard keyboard interface fed by an FIQ-managed circular buffer.
- Important symbols: `struct ams_delta_serio`, `check_data()` validating stop/parity bits, `ams_delta_serio_interrupt()` draining the FIQ buffer, regulator-backed open/close.
- Dependencies: board-specific FIQ shared buffer layout (`platform_data/ams-delta-fiq.h`), regulator API, platform IRQ, serio core.
- Integration role: bridges a nonstandard GPIO/FIQ keyboard capture path into ordinary AT keyboard serio consumers.
- Risks: depends on externally supplied platform data buffer with fixed indexing conventions; missing/late regulators cause deferred probe behavior; warning path notes malformed scan words but still forwards bytes with error flags.
- Study notes: the noteworthy part is that low-level serial sampling happens elsewhere; this file only validates and forwards decoded frames.

## `sources/bpf-next/drivers/input/serio/apbps2.c`
- Purpose: serio driver for the GRLIB APBPS2 core used on some SPARC/embedded systems.
- Important symbols: MMIO register struct `struct apbps2_regs`, ISR `apbps2_isr()`, timed write path `apbps2_write()`, OF probe that reads `freq` and programs the reload register.
- Dependencies: OF/platform APIs, big-endian MMIO helpers, serio core.
- Integration role: one-port PS/2 host adapter backed by GRLIB hardware.
- Risks: reload value depends entirely on DT `freq`; driver clears error bits by writing zero to status, assuming documented semantics; write timeout is busy-wait based.
- Study notes: a clean example of a DT-described serio host with explicit parity/frame propagation to `serio_interrupt()`.

## `sources/bpf-next/drivers/input/serio/arc_ps2.c`
- Purpose: serio driver for Synopsys ARC PS/2 controller blocks with two ports.
- Important symbols: `struct arc_ps2_data` / `struct arc_ps2_port`, shared IRQ handler `arc_ps2_interrupt()`, RX drain helper `arc_ps2_check_rx()`, address calculator `arc_ps2_calc_addr()`.
- Dependencies: platform resources, OF compatible `snps,arc_ps2`, serio core, MMIO accessors.
- Integration role: dual-port serio host that registers two child `serio` ports and multiplexes their interrupts.
- Risks: RX drain has a hard timeout and logs “hardware stuck” if status never clears; parity and overflow are mapped, but both ports share one IRQ and one device-level state block.
- Study notes: the split between controller-level state and per-port `serio` objects is the main architectural detail.

## `sources/bpf-next/drivers/input/serio/gscps2.c`
- Purpose: serio host driver for HP GSC PS/2 ports on PA-RISC workstations.
- Important symbols: `struct gscps2port`, shared global `ps2port_list`, low-level helpers `gscps2_flush()`, `gscps2_writeb_output()`, `gscps2_enable()`, shared interrupt routine `gscps2_interrupt()`.
- Dependencies: PA-RISC device/IRQ APIs, MMIO access, serio core, spinlocks.
- Integration role: handles quirky shared-interrupt keyboard/mouse PS/2 ports by quickly buffering bytes from all ports before reporting them to upper layers.
- Risks: manual buffer management and global port list make concurrency subtle; some memory-region handling is compiled out with `#if 0`; probe/remove paths use old-style raw allocation and manual cleanup.
- Study notes: the two-phase IRQ strategy is the key insight here: first drain hardware from all ports under lock, then report buffered bytes afterward to minimize shared-port interference.
