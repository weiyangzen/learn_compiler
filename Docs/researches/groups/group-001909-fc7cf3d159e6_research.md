## `sources/bpf-next/drivers/i2c/busses/i2c-fsi.c`
- Purpose: FSI-attached I2C master driver; exposes one `i2c_adapter` per hardware port discovered from controller status and DT child nodes.
- Key symbols: `struct fsi_i2c_ctrl` owns shared FSI device, FIFO size, port list, mutex; `struct fsi_i2c_port` tracks adapter, selected port, transferred byte count; register/bit macros define command, mode, status, FIFO and recovery semantics.
- Flow/dependencies: raw register access goes through `fsi_device_read/write`; `fsi_i2c_xfer()` serializes all transfers with `ctrl->lock`, selects port via `fsi_i2c_set_port()`, starts each `i2c_msg`, then polls `I2C_FSI_STAT` with `fsi_i2c_wait()`; bus recovery hooks wire into generic `i2c_generic_scl_recovery`.
- Risks/study notes: driver is entirely polling-based with controller-global locking, so all ports serialize; reset/abort handling is intricate (`fsi_i2c_abort`, `fsi_i2c_reset_bus`, `fsi_i2c_reset_engine`) and worth tracing first; `get_scl/get_sda` ignore read errors and return sampled bits only.

## `sources/bpf-next/drivers/i2c/busses/i2c-gpio.c`
- Purpose: generic bit-banged I2C master over two GPIO descriptors, using the common `i2c-algo-bit` engine.
- Key symbols: `struct i2c_gpio_private_data` bundles SDA/SCL descriptors, adapter, `i2c_algo_bit_data`, parsed platform/firmware properties, plus optional fault-injector state; `i2c_gpio_get_properties()` maps DT/ACPI booleans like open-drain, output-only, no-pullup, delay and timeout.
- Flow/dependencies: `i2c_gpio_probe()` acquires GPIOs via `devm_gpiod_get*`, configures callbacks (`setsda/setscl/getsda/getscl`), chooses timing defaults, then registers the bus with `i2c_bit_add_numbered_bus()`; depends on gpiod, firmware property API, and `i2c-algo-bit`.
- Risks/study notes: output-only SCL mode explicitly breaks strict protocol but is tolerated; slow sleepable GPIOs only warn and may hurt timing; with `CONFIG_I2C_GPIO_FAULT_INJECTOR`, debugfs can force incomplete transfers, arbitration loss, or induced panic, so that code is test-only but security-sensitive.

## `sources/bpf-next/drivers/i2c/busses/i2c-gxp.c`
- Purpose: HPE GXP platform I2C controller driver with master mode and optional target mode (`CONFIG_I2C_SLAVE`).
- Key symbols: `struct gxp_i2c_drvdata` stores MMIO base, timings, engine index, IRQ/completion state, current message pointers, state machine, and optional registered slave; master states are explicit enum constants (`ADDR_PHASE`, `RDATA_PHASE`, `WDATA_PHASE`, NACK/error/completion).
- Flow/dependencies: master transfers start with `gxp_i2c_start()` and finish via IRQ-driven state transitions in `gxp_i2c_irq_handler()`; global interrupt enable/status are handled through a shared syscon `regmap` (`i2cg_map`), per-engine registers via MMIO, and standard `i2c_slave_event()` when slave mode is enabled.
- Risks/study notes: engine selection is derived from low address bits of the remapped base pointer (`((size_t)drvdata->base & 0xf00) >> 8`), which is a visible fragility; shared global `i2cg_map` means instances coordinate through one syscon; error reporting collapses most controller faults to `-EIO`/`-ENXIO`.

## `sources/bpf-next/drivers/i2c/busses/i2c-highlander.c`
- Purpose: SMBus-oriented driver for Highlander FPGA I2C hardware on Renesas boards; supports only `I2C_SMBUS_BYTE_DATA` and `I2C_SMBUS_I2C_BLOCK`.
- Key symbols: `struct highlander_i2c_dev` tracks MMIO base, adapter, completion/IRQ mode, last read timestamp, current buffer and length; module params `iic_force_poll`, `iic_force_normal`, `iic_timeout`, `iic_read_delay` materially change behavior.
- Flow/dependencies: `highlander_i2c_smbus_xfer()` configures mode by payload length, writes command/address/data registers, then dispatches to `highlander_i2c_read()` or `_write()`; completion can be IRQ-driven or busy-polled; custom `smbus_write_data/read_data` convert between byte arrays and 16-bit register windows.
- Risks/study notes: hardware-specific read-delay workaround is central and documented as necessary to avoid garbage reads; only 1/8/16/32-byte payload lengths are accepted; timeout handling in `highlander_i2c_wait_xfer_done()` does not inspect the completion return directly, so read the control flow carefully.

## `sources/bpf-next/drivers/i2c/busses/i2c-hisi.c`
- Purpose: HiSilicon Kunpeng I2C master driver using controller FIFOs and an IRQ-driven multi-message pipeline.
- Key symbols: `struct hisi_i2c_controller` keeps transfer indices for tx/rx message and buffer positions, current messages array, completion pointer, clock/timing data, and latched error bits; timing helpers `hisi_i2c_set_scl()` and `hisi_i2c_configure_bus()` program standard/fast/high-speed modes from firmware timings.
- Flow/dependencies: `hisi_i2c_xfer()` initializes controller state, starts transfer, then IRQ handler pushes TX command/data frames and drains RX FIFO until `TRANS_CPLT`; depends on `clk`, firmware timing parsing, `i2c_recover_bus`, and standard platform IRQ/MMIO plumbing.
- Risks/study notes: timeout/error path forcibly disables interrupts, synchronizes IRQ, and triggers bus recovery before returning `-EIO`; RX/TX progress is maintained in separate indices, so mixed read/write message sequences are easier to understand by following `hisi_i2c_xfer_msg()` and `hisi_i2c_read_rx_fifo()` together; only 10-bit master mode is advertised, no target mode.

## `sources/bpf-next/drivers/i2c/busses/i2c-hix5hd2.c`
- Purpose: HiSilicon hix5hd2 I2C master driver with interrupt-driven byte sequencing and runtime PM.
- Key symbols: `struct hix5hd2_i2c_priv` holds current `i2c_msg`, completion, state machine (`INIT/RW/SND_STOP/RW_SUCCESS/RW_ERR`), clock, spinlock, transfer counters, configured bus frequency, and runtime PM device state.
- Flow/dependencies: `hix5hd2_i2c_xfer()` runtime-resumes the device, then sends each message through `hix5hd2_i2c_xfer_msg()`; IRQ handler advances read/write byte-by-byte, handles ACK/arbitration errors, optionally emits STOP, then completes; clock rate programming is done in `hix5hd2_i2c_drv_setrate()`.
- Risks/study notes: probe prints `dev_warn(priv->dev, ...)` in the clock-frequency clamp path before `priv->dev` is assigned, which is an obvious review hotspot; recovery is brute-force (`clk_disable_unprepare`, sleep, re-enable, re-init); functionality excludes SMBus quick.

## `sources/bpf-next/drivers/i2c/busses/i2c-hydra.c`
- Purpose: minimal Apple Hydra PCI bit-banged I2C adapter using `CachePD` GPIO-like bits in Hydra Mac I/O.
- Key symbols: static `hydra_bit_data` supplies `setsda/setscl/getsda/getscl` callbacks over `CachePD`; static `hydra_adap` is the only adapter instance.
- Flow/dependencies: PCI probe reserves a 4-byte subregion around `CachePD`, maps BAR0, clears output-enable bits, then registers the bus with `i2c_bit_add_bus()`; depends on `asm/hydra.h`, PCI resource helpers, and `i2c-algo-bit`.
- Risks/study notes: driver is singleton-style with global adapter/bit_data, so multi-device scaling is not designed for; open-drain behavior is emulated by toggling OE bits rather than output values; there is no locking beyond what `i2c-algo-bit`/adapter core provides.

## `sources/bpf-next/drivers/i2c/busses/i2c-i801.c`
- Purpose: full-featured Intel I801/ICH/PCH SMBus host driver covering many PCI IDs, optional IRQ mode, block-buffer mode, PEC, I2C block transactions, Host Notify, optional muxes, DMI-instantiated devices, and TCO watchdog side devices.
- Key symbols: `struct i801_priv` carries mapped SMBus base, original config register snapshots, feature bitmap, ISR state for block transactions, ACPI ownership lockout, and optional mux/TCO platform devices; `disable_features` module param masks feature bits at runtime.
- Flow/dependencies: `i801_access()` serializes with `acpi_lock`, runtime-resumes the PCI device, performs `i801_check_pre()`, dispatches simple/block/I2C-block transaction helpers, then validates status in `i801_check_post()`; IRQ path handles transaction completion, byte-by-byte block servicing, and Host Notify; probe also integrates ACPI OpRegion interception, DMI board quirks, SPD registration, mux setup, and watchdog child creation.
- Risks/study notes: this is both protocol engine and platform-integration hub, so study in layers: core transaction path, ISR/block path, probe-time feature/quirk plumbing; ACPI AML can permanently reserve the controller (`acpi_reserved`) and inhibit driver register access; remove intentionally avoids `pci_disable_device()` due documented hard-hang systems.

## `sources/bpf-next/drivers/i2c/busses/i2c-ibm_iic.c`
- Purpose: IBM PPC4xx IIC controller driver supporting normal transfers plus a bit-banged SMBus-quick emulation path for zero-length transactions.
- Key symbols: module params `iic_force_poll` and `iic_force_fast`; `iic_dev_init/reset()`, `iic_wait_for_tc()`, `iic_xfer_bytes()`, and `iic_smbus_quick()` define the main controller lifecycle; debug macros and optional register dumps are compiled from `DBG_LEVEL`.
- Flow/dependencies: probe maps OF MMIO, optionally requests IRQ, derives clock divider from OF `clock-frequency`, initializes controller, then registers a standard `i2c_adapter`; transfers validate all messages share the same address, ensure bus-free state, program address registers, and send up to 4 bytes per hardware chunk with optional repeated start across messages.
- Risks/study notes: zero-length transfers force the controller into reset and manually wiggle SDA/SCL through `directcntl`, then fully reinitialize hardware afterward; polling mode checks `signal_pending(current)` and can abort with `-ERESTARTSYS`; error recovery relies heavily on reset and buffer flushes when `EXTSTS_BCS` is not free.

## `sources/bpf-next/drivers/i2c/busses/i2c-ibm_iic.h`
- Purpose: shared register layout and bit definitions for the IBM IIC driver.
- Key symbols: `struct iic_regs` maps the 8/16-bit register block; `struct ibm_iic_private` stores adapter, MMIO pointer, waitqueue, IRQ, fast-mode flag, and clock divider; macros define controller status, control, mode, interrupt mask, transfer-count, reset, and direct-control bits.
- Integration role: this header is the hardware contract for `i2c-ibm_iic.c`; helpers like `DIRCTNL_FREE(v)` encode bus-free detection semantics used in reset and bit-bang quick transactions.
- Study notes: the split between `cntl/mdcntl/sts/extsts/xtcntlss/directcntl` is essential to reading the C file; note the driver directly uses `volatile struct iic_regs __iomem *`, so these offsets and widths are ABI-critical.

## `sources/bpf-next/drivers/i2c/busses/i2c-icy.c`
- Purpose: Zorro-bus driver for a PCF8584-compatible ICY I2C card on Amiga systems, implemented via the common `i2c-algo-pcf` framework.
- Key symbols: `struct icy_i2c` stores the adapter, S0/S1 register addresses, and an optional auto-created `ltc2990` client; callback set `icy_pcf_setpcf/getpcf/getown/getclock/waitforpin` supplies the low-level PCF8584 operations.
- Flow/dependencies: probe allocates adapter/algo data, reserves 4 bytes of Zorro memory, maps `reg_s0` and `reg_s1`, registers the bus with `i2c_pcf_add_bus()`, then scans known LTC2990 addresses and creates a client with software-node properties for board-specific measurement modes.
- Risks/study notes: IRQ support is intentionally absent because Zorro level-triggered IRQs conflict with `i2c-algo-pcf` expectations; this file mixes bus bring-up with board-sensor instantiation, so the LTC2990 software-node/property block is part of visible integration behavior.

## `sources/bpf-next/drivers/i2c/busses/i2c-img-scb.c`
- Purpose: complex IMG SCB I2C host driver supporting multiple execution modes: raw line override, interrupt-driven atomic commands, FIFO-backed automatic transfers, and fixed command sequences for reset/stop.
- Key symbols: `struct img_i2c` holds adapter, clocks, current copied message, mode, interrupt mask, accumulated line status, completion/timer state, atomic-command state, and PM/runtime details; mode enums and register/interrupt/line-status macros define most of the control logic.
- Flow/dependencies: `img_i2c_xfer()` chooses atomic mode for zero-byte writes or `I2C_M_IGNORE_NAK`, otherwise automatic FIFO mode; ISR dispatches by mode (`img_i2c_atomic`, `img_i2c_auto`, `img_i2c_sequence`, `img_i2c_raw`), with a timer checking abort conditions in automatic mode; init computes timing/prescale/filter values from clocks and DT `clock-frequency`, then performs a synchronous reset sequence.
- Risks/study notes: fatal SCL-low timeout moves the driver to `MODE_FATAL`, after which future transfers refuse service; repeated-start control depends on `SCB_CONTROL_TRANSACTION_HALT`, and the comments explain subtle version-specific behavior worth reading before changing ISR logic; runtime PM and clock gating are intertwined with completion ordering.

## `sources/bpf-next/drivers/i2c/busses/i2c-imx-lpi2c.c`
- Purpose: NXP i.MX low-power I2C driver supporting master transfers, atomic transfers, optional DMA, runtime PM, bus recovery, and target mode.
- Key symbols: `struct lpi2c_imx_struct` tracks clocks/MMIO/FIFO sizes, current buffers and counters, bitrate/mode, IRQ, bus recovery info, DMA state, and optional registered target; `struct lpi2c_imx_dma` encapsulates DMA channels, mapped buffers, RX command words, burst sizing, and fallback state; SoC-specific `imx_lpi2c_hwdata` toggles IRQ/clock runtime behavior.
- Flow/dependencies: `lpi2c_imx_xfer_common()` enables the master, emits START/STOP via `MTDR`, then selects atomic PIO, IRQ-driven PIO, or DMA; SMBus block reads use a special two-stage receive-command scheme in `lpi2c_imx_read_init()` to keep ACKs continuous; target mode is wired through `i2c_slave_event()` and shares the IRQ with master mode.
- Risks/study notes: DMA path is sophisticated and includes a second TX DMA stream to feed receive commands for long reads; fallback to PIO is allowed only before DMA actually starts (`using_pio_mode`); target reinitialization on system resume is explicit because register context is lost across power-down.
