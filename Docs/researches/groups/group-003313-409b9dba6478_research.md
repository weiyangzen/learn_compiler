## `sources/bpf-next/drivers/spi/spi.c`
Purpose: Linux SPI core implementation. It defines the `spi` bus, SPI device/controller lifecycle, sysfs statistics, driver matching/probing, queued transfer execution, DMA mapping, DT/ACPI enumeration, message validation/optimization, and public sync/async APIs.

Important symbols/configuration:
- Bus and registration: `spi_bus_type`, `__spi_register_driver()`, `spi_register_controller()`, `spi_unregister_controller()`, `spi_alloc_device()`, `spi_add_device()`, `spi_new_device()`.
- Queueing/execution: `spi_transfer_one_message()`, `__spi_pump_messages()`, `spi_finalize_current_message()`, `spi_controller_initialize_queue()`.
- Validation/optimization: `__spi_validate()`, `spi_split_transfers_maxsize()`, `spi_split_transfers_maxwords()`, `spi_optimize_message()`.
- Enumeration: `of_register_spi_devices()`, `acpi_register_spi_devices()`, `spi_register_board_info()`.
- Statistics/sysfs: per-CPU `spi_statistics`, generated `statistics/*` attributes for controllers and devices.
- Timing/CS: `spi_set_cs()`, `spi_delay_to_ns()`, `spi_delay_exec()`, `spi_set_cs_timing()`.

Dependencies:
- Core kernel device model, sysfs, runtime PM, DMA API, GPIO descriptors, OF/ACPI/fwnode, kthread worker API, PTP timestamp helpers, tracepoints, percpu stats.
- SPI controller drivers plug in via callbacks like `setup`, `transfer_one`, `transfer_one_message`, `prepare_message`, `can_dma`, `optimize_message`.

Integration role:
- This is the central glue between SPI protocol drivers, SPI controller drivers, firmware enumeration, and userspace-visible device objects.
- `spidev.c` and all controller drivers rely on these exported interfaces and invariants.

Risks:
- Concurrency is subtle: queue state, `io_mutex`, `bus_lock_mutex`, `queue_lock`, completion ordering, and suspend interaction must align.
- CS handling has many branches (GPIO CS, active-high, multi-CS, CS timing, emulated `SPI_CS_WORD`), so controller-specific bugs can surface as wrong line toggling.
- DMA fallback path mutates message state (`dummy_tx/rx`, mapped SGs, fallback-to-PIO) and is easy to mis-handle in controller drivers.
- Firmware parsing rejects inconsistent lane maps / widths and multi-CS misuse; errors here block device creation.
- Message optimization alters transfer lists and depends on balanced unoptimize/release paths.

Study notes:
- Read this as subsystems: registration/enumeration, transfer engine, validation/optimization, then helpers.
- Tracepoints (`trace/events/spi.h`) and sysfs statistics are the main observability hooks.
- The immediate sync fast-path in `__spi_sync()` bypasses queueing only when `queue_empty` and `!must_async`.

## `sources/bpf-next/drivers/spi/spidev.c`
Purpose: generic userspace SPI character driver. It exposes `/dev/spidevB.C` nodes and translates `read`, `write`, and `SPI_IOC_*` ioctls into `spi_message` transfers.

Important symbols/configuration:
- Device bookkeeping: `struct spidev_data`, `device_list`, `minors`, `SPIDEV_MAJOR`, `N_SPI_MINORS`, module param `bufsiz`.
- I/O paths: `spidev_read()`, `spidev_write()`, `spidev_message()`, `spidev_ioctl()`, `spidev_compat_ioctl()`.
- Probe/remove: `spidev_probe()`, `spidev_remove()`, `spidev_spi_driver`, `spidev_class`.
- Mode filtering: `SPI_MODE_MASK`; userspace can only modify whitelisted mode bits.

Dependencies:
- SPI core APIs from `spi.c`, userspace copy helpers, char-device registration, OF/ACPI match tables.
- Uses bounce buffers (`tx_buffer`, `rx_buffer`) rather than mapping user memory directly.

Integration role:
- Binds to explicitly allowed SPI device IDs / OF compatibles / ACPI IDs and exposes a raw SPI escape hatch for development and simple userland tooling.
- `spidev_of_check()` intentionally rejects plain `"spidev"` DT compatibles.

Risks:
- Userspace can reconfigure bus parameters per device; on shared buses, wrong mode settings can break other devices.
- All payloads go through fixed-size bounce buffers; large messages fail with `-EMSGSIZE`.
- `spidev_message()` aligns internal buffer consumption to `ARCH_DMA_MINALIGN`, so apparent transfer capacity is lower than raw `bufsiz`.
- This is not a production-quality hardware description path; ACPI table comments and DT checks explicitly warn against using it as the final driver model.

Study notes:
- The ioctl path is the real feature surface; `read`/`write` are simple half-duplex helpers.
- `SPI_IOC_WR_MAX_SPEED_HZ` updates `spidev->speed_hz` but restores `spi->max_speed_hz` after `spi_setup()`, so the stored per-file default matters more than persistent device mutation.
- Probe gating via match-data callbacks is easy to miss and is the main policy mechanism here.

## `sources/bpf-next/drivers/spmi/Kconfig`
Purpose: Kconfig menu for the SPMI subsystem and controller driver selection.

Important symbols/configuration:
- Top-level `menuconfig SPMI` enables the subsystem.
- Controller options: `SPMI_APPLE`, `SPMI_HISI3670`, `SPMI_MSM_PMIC_ARB`, `SPMI_MTK_PMIF`.
- Dependency signals include `ARCH_*`, `COMPILE_TEST`, `HAS_IOMEM`, and `IRQ_DOMAIN_HIERARCHY`.

Dependencies:
- Build-time only; ties architecture families to their controller implementations.
- `SPMI_MSM_PMIC_ARB` defaults on `ARCH_QCOM`.

Integration role:
- Determines which objects from `drivers/spmi/Makefile` are built and which controller backends become available.

Risks:
- Minimal logic here; the main study point is that interrupt-domain capable controllers explicitly select `IRQ_DOMAIN_HIERARCHY`, hinting at nested IRQ handling in their implementations.

Study notes:
- This file is the high-level map of supported controller families in this subset.
- `COMPILE_TEST` makes these drivers available for non-native build coverage.

## `sources/bpf-next/drivers/spmi/Makefile`
Purpose: build wiring for the SPMI framework and controller drivers.

Important symbols/configuration:
- Core objects under `CONFIG_SPMI`: `spmi.o`, `spmi-devres.o`.
- Controller objects keyed by their Kconfig symbols: Apple, HiSilicon, Qualcomm PMIC arbiter, MediaTek PMIF.

Dependencies:
- Pure Kbuild integration; object inclusion is entirely Kconfig-driven.

Integration role:
- Shows the split between framework/devres helpers and platform-specific controller implementations.

Risks:
- None in runtime behavior; the main takeaway is which files are intended as reusable framework support versus SoC-specific backends.

Study notes:
- `spmi-devres.o` is built with the core and is intended to be shared by multiple controller drivers in this directory.

## `sources/bpf-next/drivers/spmi/hisi-spmi-controller.c`
Purpose: HiSilicon 3670 SPMI controller platform driver implementing SPMI read/write command callbacks over MMIO registers.

Important symbols/configuration:
- Register layout macros: `SPMI_APB_SPMI_*`, `SPMI_CHANNEL_OFFSET`, `SPMI_SLAVE_OFFSET`.
- Transfer limits: `SPMI_CONTROLLER_MAX_TRANS_BYTES` and `SPMI_CONTROLLER_TIMEOUT_US`.
- Driver state: `struct spmi_controller_dev` with controller pointer, base, spinlock, and firmware-selected channel.
- Core ops: `spmi_read_cmd()`, `spmi_write_cmd()`, `spmi_controller_wait_for_done()`, `spmi_controller_probe()`.

Dependencies:
- Platform device + OF property `"hisilicon,spmi-channel"`.
- SPMI framework devres helpers: `devm_spmi_controller_alloc()` and `devm_spmi_controller_add()`.

Integration role:
- Supplies `read_cmd`/`write_cmd` callbacks to the generic SPMI core so child SPMI devices can transact through this controller.

Risks:
- Polling/`udelay()`-based completion with a 1 ms timeout may be sensitive to slow hardware or clocks.
- Manual endian conversion on 32-bit data windows is critical; mistakes would silently corrupt multi-byte payloads.
- Access is serialized with a spinlock, so long MMIO polls hold interrupts off.
- Error logging in the read path prints `bc + 1`, which looks suspicious relative to other length handling.

Study notes:
- The implementation supports up to 16-byte transfers by chunking through four 32-bit data registers.
- Probe uses `devm_ioremap()` on the raw resource start/size rather than the newer helper wrappers.

## `sources/bpf-next/drivers/spmi/spmi-apple-controller.c`
Purpose: Apple SoC SPMI controller driver with a compact register interface and polling-based TX/RX FIFO handling.

Important symbols/configuration:
- Registers: `SPMI_STATUS_REG`, `SPMI_CMD_REG`, `SPMI_RSP_REG`.
- Status bit: `SPMI_RX_FIFO_EMPTY`.
- Driver state: `struct apple_spmi { void __iomem *regs; }`.
- Helpers/ops: `apple_spmi_pack_cmd()`, `apple_spmi_wait_rx_not_empty()`, `spmi_read_cmd()`, `spmi_write_cmd()`, `apple_spmi_probe()`.

Dependencies:
- Platform device + OF compatibles `"apple,t8103-spmi"` and `"apple,spmi"`.
- `readl_poll_timeout()` via `poll_reg` macro.
- SPMI devres helpers.

Integration role:
- Provides Apple-specific command packing and FIFO protocol while registering as a standard `spmi_controller`.

Risks:
- `apple_spmi_pack_cmd()` uses `opc | sid << 8 | saddr << 16 | (len - 1) | (1 << 15)`; the `(len - 1)` placement is non-obvious and worth cross-checking against hardware docs.
- `while ((j < 4) & (i < len))` uses bitwise `&` instead of logical `&&`; it still evaluates truthily for booleans but is unusual and worth scrutiny.
- No explicit locking appears around command/data FIFO access, so correctness assumes serialized framework usage or controller tolerance.

Study notes:
- Read and write are symmetric: issue command, then consume or produce 32-bit words in little chunks.
- Error handling is intentionally thin; this file is much smaller than the HiSilicon/MediaTek backends.

## `sources/bpf-next/drivers/spmi/spmi-devres.c`
Purpose: devres wrappers for SPMI controller allocation and registration.

Important symbols/configuration:
- `devm_spmi_controller_alloc()` wraps `spmi_controller_alloc()` and arranges `spmi_controller_put()` on release.
- `devm_spmi_controller_add()` wraps `spmi_controller_add()` and arranges `spmi_controller_remove()` on release.

Dependencies:
- Device resource management (`devres_alloc`, `devres_add`) and SPMI core allocation/add/remove APIs.

Integration role:
- Shared helper layer used by controller drivers such as the HiSilicon and Apple backends to reduce manual cleanup code.

Risks:
- Very small surface; the main requirement is understanding the lifecycle difference between `*_alloc` and `*_add` helpers so drivers do not double-remove or leak references.

Study notes:
- This file documents the expected SPMI controller ownership model more clearly than comments elsewhere: allocation and bus registration are distinct devres-managed steps.

## `sources/bpf-next/drivers/spmi/spmi-mtk-pmif.c`
Purpose: MediaTek PMIF/SPMI controller driver. It handles PMIF software-interface transactions, optional SPMI command arbitration, SoC-specific register maps, clocks, and SPMI-resident interrupt routing for newer hardware.

Important symbols/configuration:
- Per-SoC register maps: `mt6873_regs`, `mt8195_regs`, `mt6873_spmi_regs`, `mt8195_spmi_regs`, described by `struct pmif_data`.
- Runtime state: `struct pmif`, `struct pmif_bus`, `struct ch_reg`.
- Transfer ops: `pmif_arb_cmd()`, `pmif_spmi_read_cmd()`, `pmif_spmi_write_cmd()`.
- IRQ support: `mtk_spmi_handle_chained_irq()`, `mtk_spmi_rcs_irq_*`, `mtk_spmi_irq_init()`.
- Probe/remove: `mtk_spmi_bus_probe()`, `mtk_spmi_probe()`, `mtk_spmi_remove()`.

Dependencies:
- OF-only platform binding, multiple named register regions (`pmif`, `spmimst`), clock bulk APIs, chained IRQ support, IRQ domains, SPMI framework.
- `spmi_ver` and `num_spmi_buses` in `pmif_data` gate interrupt support and multi-bus topology.

Integration role:
- This is the most feature-rich backend in the subset: it instantiates one or more `spmi_controller`s from a PMIF block and exposes per-slave interrupt fanout through an IRQ domain.

Risks:
- Multi-bus probing is complex: controller objects are per child node on newer SoCs, but shared PMIF channel metadata (`arb->chan`) is set once afterward.
- Read/write transfers are limited to 4 bytes and rely on FSM polling under raw spinlock; timeouts can leave the channel needing explicit `VLD_CLR`.
- IRQ translation intentionally ignores `intspec[1]`; downstream drivers must read the PMIC’s own interrupt status to disambiguate sub-IRQs.
- Manual clock get/put and non-devm `spmi_controller_add/remove` require careful remove-path symmetry.

Study notes:
- The file has two layers: PMIF data path and optional SPMI interrupt-controller path.
- `pmif_data` is the key abstraction for comparing SoC variants; `mt8196` adds `spmi_ver = 2` and `num_spmi_buses = 2`, which is what activates the newer IRQ/multi-bus behavior.
